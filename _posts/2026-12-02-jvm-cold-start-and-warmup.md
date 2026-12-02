---
title: "JVM 은 Ready 여도 첫 요청이 느리다 - Cold Start 의 세 가지 비용과 Warm-up"
date: 2026-12-02 09:00:00 +0900
categories: [Backend, JVM]
tags: [jvm, jit, warmup, appcds, crac, kubernetes, spring-boot]
permalink: /posts/jvm-cold-start-and-warmup/
description: 하나의 현상처럼 보이지만 클래스 로딩, JIT 승급, 프레임워크 초기화는 서로 다른 비용이다. 각각의 원인과 처방을 정리했다.
---

롤링 업데이트가 끝나고 새 파드가 `Ready` 를 보고하면 트래픽이 들어온다. 그런데 첫 요청이 수 초 걸린다. 두 번째부터는 수십 밀리초. 몇 분 지나면 아무 일도 없었던 것처럼 정상으로 돌아온다.

모니터링 그래프에는 배포 시각마다 뾰족한 봉우리가 찍힌다. 재현도 안 되고, 부하가 몰린 것도 아니고, 코드를 되돌려도 똑같다.

이걸 뭉뚱그려 "JVM Warm-up 문제" 라고 부르지만, 실제로는 **성격이 다른 세 가지 비용**이 같은 시점에 겹쳐서 나타나는 현상이다. 처방이 각각 다르기 때문에, 어느 비용이 지배적인지 모르면 엉뚱한 해법에 시간을 쓰게 된다.

이 글은 그 세 가지를 분리하고, 가장 저렴한 순서로 적용하는 방법까지 정리한 것이다.

## Ready 인데 첫 호출이 느린 이유

먼저 짚어야 할 것은 `Ready` 의 의미다. Kubernetes 의 readiness probe 는 "포트가 열렸고 응답한다" 를 확인할 뿐, 애플리케이션이 **최고 속도로 동작할 준비가 되었는지**는 모른다.

> The kubelet uses readiness probes to know when a container is ready to start accepting traffic.

*— Kubernetes Documentation, Configure Liveness, Readiness and Startup Probes*

트래픽을 받을 수 있는 상태와 제대로 처리할 수 있는 상태는 다르다. 그 간격에서 세 가지 비용이 청구된다.

### 1) 클래스 로딩

Java 는 클래스를 미리 다 읽어두지 않는다. 처음 쓰이는 순간에 로드한다. 클래스 하나당 이 과정을 거친다.

```text
jar 안의 .class 읽기(압축 해제)
  → 파싱
  → 검증 (bytecode verifier)
  → 준비 (static 필드 할당)
  → 해석 (심볼릭 참조 해소)
  → 초기화 (<clinit> 실행)
```

여기서 **검증**이 비싸다. 바이트코드가 타입 안전한지 데이터플로 분석을 돌린다. 스택 높이가 맞는지, 로컬 변수 타입이 일관적인지, 분기 대상이 유효한지를 전부 확인한다.

Spring Boot 애플리케이션이면 의존성까지 합쳐 1만 ~ 3만 개 클래스가 이 과정을 통과한다. 그리고 그 결과는 힙과 메타스페이스에만 존재한다. 프로세스가 죽으면 사라지고, 다음 기동에서 처음부터 다시 한다.

**중요한 점은 이 비용이 부하를 줘도 줄어들지 않는다는 것이다.** 요청을 많이 보내는 것과 클래스를 빨리 읽는 것은 무관하다. 이쪽은 AppCDS 나 Leyden AOT 캐시의 영역이다.

### 2) 인터프리터에서 네이티브까지

JIT 컴파일된 코드가 없는 상태에서는 인터프리터가 바이트코드를 한 줄씩 해석한다. 네이티브 코드 대비 대략 10 ~ 50 배 느리다.

HotSpot 은 다섯 단계로 나눠 올린다.

| Tier | 내용 |
| --- | --- |
| 0 | 인터프리터, 프로파일 수집 |
| 1 | C1, 프로파일링 없음 (단순 메서드의 최종 단계) |
| 2 | C1, 제한적 프로파일링 (C2 큐가 밀릴 때) |
| 3 | C1, 완전 프로파일링 (기본 승급 경로) |
| 4 | C2, 최적화 총동원 |

기본 임계치는 Tier 3 가 약 1,500 회 호출, Tier 4 가 약 10,000 회다.

```text
-XX:Tier3InvocationThreshold=200   # 실제 승급은 복합 조건으로 판단
-XX:Tier4InvocationThreshold=5000  # 호출 + 루프 백엣지 카운터 합산
```

정확히는 호출 횟수와 루프 백엣지 카운터를 합산해 판단하므로 단순 곱셈은 아니지만, 체감상 **피크 성능까지 가려면 특정 코드 경로를 수천에서 1만 번 통과해야 한다**는 결론은 같다.

**왜 미리 컴파일하지 않는가**

여기가 핵심이다. "그냥 처음부터 네이티브로 컴파일하면 되지 않나" 라는 질문의 답은, C2 의 성능이 **런타임 관측에서 나온다**는 것이다.

✔ **타입 프로파일 기반 인라이닝** — `List.get()` 호출부에서 실제로 들어온 수신 타입이 `ArrayList` 하나뿐이면(monomorphic), 가상 호출을 제거하고 본문을 인라이닝한다. 다형성 디스패치를 없애는 것이 가장 큰 성능 요인인데, 무엇이 들어오는지 봐야만 할 수 있다.

✔ **분기 예측** — 한 번도 타지 않은 분기는 코드 생성에서 제외한다(uncommon trap). 예외 경로와 null 체크 실패 경로가 사라지면서 코드가 작아지고 명령어 캐시 효율이 올라간다.

✔ **탈출 분석(escape analysis)** — 메서드 밖으로 새어나가지 않는 객체는 힙 할당 자체를 제거한다.

전부 "증거 기반" 최적화다. 그리고 전제가 깨지면 **역최적화(deoptimization)** 가 발생해 인터프리터로 되돌아간다. Warm-up 중에 다양한 입력이 들어오면 재컴파일이 반복되고, Warm-up 이 생각보다 길어지는 이유가 이것이다.

GraalVM Native Image 의 피크 성능이 종종 Warm-up 된 C2 보다 낮은 것도 같은 이유다. 프로파일 없이 보수적으로 컴파일해야 하니까.

### 3) 프레임워크 초기화

실무에서는 순수 JVM 요인보다 이쪽이 체감 지연의 더 큰 비중을 차지하는 경우가 많다.

✔ **클래스패스 스캐닝** — `@ComponentScan` 이 패키지를 훑으며 애노테이션 메타데이터를 읽는다.

✔ **프록시 생성** — `@Transactional`, `@Async`, AOP 가 CGLIB 또는 JDK 동적 프록시 클래스를 **런타임에 바이트코드로 생성**한다. 생성된 클래스는 다시 로딩과 검증을 거친다. 1) 번 비용이 한 번 더 발생하는 셈이다.

✔ **Jackson** — 타입별 `JsonSerializer` / `JsonDeserializer` 를 첫 사용 시점에 리플렉션으로 분석해 만들고 캐싱한다.

✔ **Bean Validation** — 제약 메타데이터 구성이 역시 첫 호출 때.

✔ **Hibernate** — 엔티티 메타모델 구축, 쿼리 플랜 캐시 초기 미스.

**커넥션 풀은 이미 맺혀 있다**

여기서 흔한 오해를 하나 정리하자. "커넥션 풀이 처음 연결하는 비용이 비싸다" 는 설명은 절반만 맞다.

HikariCP 는 `minimumIdle` 만큼 커넥션을 기동 시점에 선점한다. TCP 핸드셰이크와 TLS 협상은 그때 끝난다. 그런데도 첫 쿼리가 느린 이유는 그 **위 레이어**에 있다.

| 지점 | 내용 |
| --- | --- |
| JDBC 드라이버 | 커넥션 생성 경로와 쿼리 실행 경로는 다른 코드다 |
| PreparedStatement | 캐시 미스 |
| Hibernate | 쿼리 플랜 캐시 미스 |
| DB 옵티마이저 | 첫 실행 계획 수립 |

Redis 도 같다. 커넥션은 있지만 Lettuce 의 커맨드 인코더·디코더와 직렬화 경로가 첫 호출에서 초기화된다.

그래서 기동 시점에 `SELECT 1` 같은 no-op 쿼리를 돌리는 처방이 유효하다. 목적은 **커넥션 확보가 아니라 쿼리 경로 통과**다.

## Kubernetes 에서 증폭되는 이유

같은 애플리케이션이 로컬에서는 멀쩡한데 클러스터에서 유난히 느리다면, CPU limit 을 먼저 보자.

JIT 컴파일은 기동 시점에 CPU 를 집중적으로 쓴다. 컴파일러 스레드(`C1 CompilerThread`, `C2 CompilerThread`)가 애플리케이션 스레드와 CPU 를 경쟁한다. 그런데 Kubernetes 의 CFS CPU limit 은 그 버스트를 스로틀링한다.

결과적으로 **Warm-up 을 하려는 작업 때문에 Warm-up 이 느려지는 역설**이 생긴다.

### 1) CPU limit 을 request 보다 높게

가장 효과가 큰 조치다.

```yaml
resources:
  requests:
    cpu: "500m"      # 평상시 필요량
    memory: "1Gi"
  limits:
    cpu: "2"         # 기동 시 버스트 허용
    memory: "1Gi"
```

CPU 를 늘릴 수 없는 상황이라면 C2 를 포기하는 선택지가 있다.

```text
-XX:TieredStopAtLevel=3
```

Warm-up 이 절반으로 줄고 피크 성능을 5% 정도 내주는 거래다. 단기 실행 워크로드에는 괜찮지만, 장시간 돌면서 처리량이 중요한 서비스에는 권하지 않는다.

### 2) startupProbe 는 필수

Warm-up 이 끝나기 전에 liveness 체크가 실패하면 kubelet 이 컨테이너를 죽이고, 재시작 루프에 빠진다.

```yaml
startupProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  failureThreshold: 60
  periodSeconds: 2        # 최대 120초 대기

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  periodSeconds: 2
```

> Startup probes are useful for Pods that have containers that take a long time to come into service. Rather than set a long liveness interval, you can configure a separate configuration for probing the container as it starts up.

*— Kubernetes Documentation, Pod Lifecycle*

## 해법 지도

세 가지 비용에 각각 다른 처방이 붙는다. 서로 대체재가 아니라 보완재다.

| 비용 | 성격 | 처방 |
| --- | --- | --- |
| 클래스 로딩·검증 | startup | AppCDS, Leyden AOT 캐시 |
| 인터프리터 → JIT 승급 | warmup | 부하 주입 (호출 횟수 확보) |
| Jackson·프록시·Validation | warmup | 부하 주입 (실제 DTO 경로 통과) |
| DB / Redis 쿼리 경로 | warmup | 앱 내부 Warm-up |
| CPU 스로틀링 | 환경 | Burstable QoS |

모든 해법의 공통된 방향성이 하나 있다. **학습 결과를 프로세스 밖으로 꺼내 영속화하는 것**이다.

| 기술 | 무엇을 영속화하나 |
| --- | --- |
| AppCDS | 파싱·검증된 클래스 메타데이터 |
| Leyden AOT 캐시 | 위 + 로딩 / 링킹 + 프로파일 |
| CRaC | Warm-up 된 프로세스 메모리 전체 |
| ReadyNow (Azul Prime) | JIT 컴파일 프로파일 |
| Native Image | 컴파일 결과물 자체 |

JVM 의 Cold Start 는 버그가 아니라 설계상의 거래다. "무엇이 실제로 실행되는지 보고 나서 최적화한다" 는 전략을 택한 대가로, 그 학습이 프로세스 수명에 묶여 있다. 재시작마다 전액 재지불이다.

## 빠르게 적용하기

CRaC 나 Native Image 로 바로 가기 전에, 비용 대비 효과가 훨씬 좋은 순서가 있다.

| 순서 | 조치 | 비용 | 효과 |
| --- | --- | --- | --- |
| 1 | startupProbe 추가 | 0 | 재시작 루프 방지 |
| 2 | CPU limit > request | 0 | 가장 큼 |
| 3 | postStart 로 자체 트래픽 주입 | 거의 0 | 첫 요청 레이턴시 |
| 4 | readiness 그룹에 Warm-up 상태 추가 | 코드 소량 | 트래픽 차단 정확도 |
| 5 | 로드밸런서 slow start | 설정 | 잔여 콜드 JIT 흡수 |

### 1) AppCDS — 빌드 시점에 아카이브 생성

클래스 로딩 비용은 이것으로만 줄어든다. 멀티스테이지 빌드로 이미지 안에 아카이브를 포함시킨다.

```dockerfile
FROM eclipse-temurin:21-jre AS trainer
COPY app.jar /app.jar
# training run - 컨텍스트 로드 직후 종료
RUN java -XX:ArchiveClassesAtExit=/app.jsa \
         -Dspring.context.exit=onRefresh \
         -jar /app.jar

FROM eclipse-temurin:21-jre
COPY --from=trainer /app.jsa /app.jsa
COPY app.jar /app.jar
ENTRYPOINT ["java","-XX:SharedArchiveFile=/app.jsa","-jar","/app.jar"]
```

JDK 19+ 라면 한 줄로 합칠 수도 있다.

```text
-XX:+AutoCreateSharedArchive -XX:SharedArchiveFile=/tmp/app.jsa
```

### 2) postStart 로 트래픽 주입 — 빌드 없이

3) 번을 **코드 없이** 하는 방법이 있다. Warm-up 시나리오를 ConfigMap 에 넣고 postStart 에서 실행하면, 애플리케이션 빌드 사이클과 완전히 분리된다. 엔드포인트를 추가하고 싶으면 ConfigMap 만 고치고 롤아웃하면 된다.

평문 파일로 HTTP 요청을 정의하고 반복 실행까지 되는 도구로 [Hurl](https://hurl.dev) 이 잘 맞는다. Rust 로 작성된 단일 바이너리이고 엔진은 libcurl 이다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: warmup-hurl
data:
  warmup.hurl: |
    GET http://localhost:8080/api/items
    HTTP 200

    POST http://localhost:8080/api/orders
    Content-Type: application/json
    {
      "itemId": 1001,
      "qty": 2
    }
    HTTP 200

  run.sh: |
    #!/bin/sh
    # 포트가 열릴 때까지 대기
    until wget -qO- http://localhost:8080/actuator/health/liveness >/dev/null 2>&1; do
      sleep 0.5
    done
    # --repeat 이 총 횟수, --jobs 가 동시성
    hurl --test --repeat ${REPEAT:-2000} --jobs ${JOBS:-20} \
         --no-assert --no-output /warmup/warmup.hurl
```

```yaml
containers:
  - name: app
    image: myapp:1.0
    env:
      - { name: REPEAT, value: "2000" }
      - { name: JOBS,   value: "20" }
    lifecycle:
      postStart:
        exec:
          command: ["/bin/sh", "/warmup/run.sh"]
    volumeMounts:
      - { name: warmup, mountPath: /warmup }
volumes:
  - name: warmup
    configMap:
      name: warmup-script
      defaultMode: 0755
```

**postStart 가 완료될 때까지 컨테이너가 Ready 에 도달하지 않는다**는 성질 덕에, 별도 게이트 로직 없이 이것만으로 트래픽 차단이 된다.

단, postStart 는 ENTRYPOINT 와 **동시에** 트리거된다.

> The PostStart hook handler call is initiated when a container is created, meaning the container ENTRYPOINT and the PostStart hook are triggered simultaneously.

*— Kubernetes Documentation, Container Lifecycle Hooks*

그래서 `httpGet` 훅은 쓸 수 없고, 위처럼 `exec` + 포트 대기 루프여야 한다.

### 3) 앱 내부 Warm-up — 쓰기 경로용

외부에서 때리는 방식으로는 쓰기 엔드포인트를 데울 수 없다. 이쪽은 코드가 한 번 필요하다. 대신 대상 목록을 프로퍼티로 빼면 이후에는 ConfigMap 만 고치면 된다.

```java
@Component
@ConditionalOnProperty(name = "warmup.enabled", havingValue = "true")
public class WarmupRunner implements ApplicationListener<ApplicationReadyEvent> {

    private final AtomicBoolean executed = new AtomicBoolean(false);
    private final JdbcTemplate jdbcTemplate;
    private final WarmupHealthIndicator indicator;

    @Override
    public void onApplicationEvent(ApplicationReadyEvent event) {
        // 중복 실행 방지
        if (!executed.compareAndSet(false, true)) {
            return;
        }

        // 커넥션이 아니라 쿼리 경로를 데우는 것이 목적
        for (int i = 0; i < 50; i++) {
            jdbcTemplate.queryForObject("SELECT 1", Integer.class);
        }

        indicator.markReady();
    }
}
```

HealthIndicator 를 readiness 그룹에만 포함시킨다. liveness 에 넣으면 Warm-up 중에 컨테이너가 죽는다.

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState,db,warmup
        liveness:
          include: livenessState        # warmup 제외
```

### 4) Warm-up 횟수는 얼마나

| 목표 | 총 호출 | 동시성 | 소요 |
| --- | --- | --- | --- |
| C1 진입 (체감 개선 대부분) | 1,500 ~ 2,000 | 10 | 2 ~ 5초 |
| C1 충분 + 커넥션풀·Jackson 안정 | 3,000 ~ 5,000 | 20 | 5 ~ 15초 |
| C2 진입 | 10,000+ | 20 ~ 50 | 30초 이상 |

C1 까지가 비용 대비 효과의 대부분이다. C2 를 노리면 배포 시간이 길어지고, 롤링 업데이트가 느려져 전체 배포 리스크가 커진다. **3,000 회 / 동시 20** 정도가 현실적인 시작점이다.

여러 엔드포인트가 있다면 각각 수백 회씩 나누는 편이 한 엔드포인트 1만 회보다 효과적이다. 공통 경로(Jackson, Validation, 커넥션 풀)는 어차피 공유되기 때문이다.

## 주의할 점

### 1) /actuator/health 만 때리는 것은 의미가 없다

첫 요청이 느린 실제 비용은 Jackson 역직렬화, Bean Validation, MVC 메시지 컨버터 체인에 있다. health 엔드포인트는 이 경로를 전혀 지나지 않는다.

**Warm-up 요청은 반드시 실제와 같은 DTO 로 JSON 바디를 주고받아야 한다.** Warm-up 전용 DTO 를 쓰더라도 실제 DTO 가 사용하는 validation 애노테이션을 모두 포함시켜야 의미가 있다.

### 2) 쓰기 엔드포인트

`POST /api/orders` 를 3,000 번 때리면 실제 주문 3,000 건이 들어간다. 대응은 셋 중 하나다.

| 방식 | 안전성 | 데워지는 범위 |
| --- | --- | --- |
| Warm-up 전용 컨트롤러 (역직렬화 + 검증만) | 높음 | HTTP ~ Validation |
| 플래그 헤더 + `setRollbackOnly()` | 중간 | DB 트랜잭션까지 |
| 읽기만 외부 주입 + 쓰기는 앱 내부 | 높음 | 전체 (코드 필요) |

첫 번째가 가장 안전하고, 실제 비용 지점은 대부분 데워진다. DB 트랜잭션 경로까지 반드시 데워야 할 때만 두 번째로 가되, 롤백 보장을 테스트로 묶어 두어야 한다.

### 3) initContainer 로는 할 수 없다

initContainer 는 메인 컨테이너가 시작되기 **전에** 완료된다. 때릴 대상이 아직 없으므로 애플리케이션 Warm-up 은 불가능하다. JIT 프로파일과 힙은 프로세스 메모리에 있어서 다른 컨테이너에서 데워도 넘어오지 않는다.

예외는 initContainer 안에서 앱을 직접 띄우고 부하를 준 뒤 **CDS 아카이브를 emptyDir 에 떨어뜨리는** 패턴이다. 이건 Warm-up 이 아니라 아카이브 생성이다.

### 4) 부하 도구가 CPU 를 먹는다

같은 파드에서 부하를 주면 그 프로세스가 JIT 컴파일러 스레드와 CPU 를 경쟁한다. 사이드카로 분리할 경우 limit 을 낮게 묶어 두어야 한다.

```yaml
resources:
  requests: { cpu: 50m,  memory: 32Mi }
  limits:   { cpu: 300m, memory: 64Mi }
```

로컬에서 Cold Start 를 측정할 때도 같은 이유로 부하 도구를 별 머신에 두거나 `taskset` 으로 코어를 분리해야 한다.

### 5) 측정은 깨끗한 환경에서

Linux 파일시스템 캐싱 때문에 두 번째 측정부터는 비현실적으로 빨라진다. 시작 시간을 비교할 때는 OS 재시작 후나 새 노드에서 재야 한다.

## 정리

**요약**

✔ Cold Start 는 하나의 현상이 아니라 **클래스 로딩(startup)**, **JIT 승급(warmup)**, **프레임워크 초기화(warmup)** 세 가지 비용이 겹친 것이다

✔ 부하 주입은 2번과 3번만 해결한다. 클래스 로딩은 AppCDS 의 몫이고 부하로는 줄지 않는다

✔ C2 의 성능은 런타임 프로파일에서 나온다. 그래서 미리 컴파일할 수 없고, 그래서 호출 횟수가 필요하다

✔ Kubernetes 에서는 CFS CPU 스로틀링이 모든 노력을 무력화할 수 있다. **CPU limit 부터 확인한다**

✔ ConfigMap + postStart + Hurl 조합이면 애플리케이션 빌드 없이 Warm-up 을 적용하고 수정할 수 있다

✔ 가장 비싼 해법(CRaC, Native Image)은 가장 나중에 검토한다

## 📚 Reference

**Kubernetes**

- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)

**JVM / Startup**

- [Project CRaC - docs](https://github.com/CRaC/docs)
- [Spring Boot - Checkpoint and Restore With the JVM](https://docs.spring.io/spring-boot/reference/packaging/checkpoint-restore.html)
- [BellSoft - How to reduce Java application startup time](https://bell-sw.com/blog/how-to-reduce-java-application-startup-time/)

**사례**

- [Solving Java Warmup Issues in Kubernetes](https://www.xflowpay.com/blog/best-practices-to-solve-java-warmup-issues-in-kubernetes)

**도구**

- [Hurl - Running Tests](https://hurl.dev/docs/running-tests.html)
- [oha](https://github.com/hatoo/oha) / [hey](https://github.com/rakyll/hey) / [vegeta](https://github.com/tsenart/vegeta)
