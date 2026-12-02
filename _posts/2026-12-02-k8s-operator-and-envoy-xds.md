---
title: "Kubernetes Operator 는 결국 동기화 배치다 - Envoy xDS 로 이해하는 CRD 와 reconcile"
date: 2026-12-02 11:00:00 +0900
categories: [Backend, Kubernetes]
tags: [kubernetes, operator, crd, reconcile, envoy, xds, istio, strimzi, java, control-plane]
description: reconcile 이라는 단어가 어렵게 느껴진다면, 이미 만들어 본 @Scheduled 동기화 배치에서 출발하면 된다. Envoy xDS 컨트롤 플레인을 Operator 로 옮기는 과정으로 CRD 와 Controller 를 정리했다.
permalink: /posts/k8s-operator-and-envoy-xds/
image:
  path: /assets/img/posts/k8s-operator-xds/sync-batch-vs-operator.svg
  alt: Spring @Scheduled 동기화 배치와 Kubernetes Operator 의 구조 대조
---

<style>
/* 이 글에만 적용되는 레이아웃 보정 (테마 파일은 건드리지 않음) */
@media (min-width: 1200px) {
  #main-wrapper > .container { max-width: 1400px; }
  .post .content > p,
  .post .content > ul,
  .post .content > ol,
  .post .content > blockquote { max-width: 1000px; }
}
@media (min-width: 1650px) {
  #main-wrapper > .container { max-width: 1680px; }
}
.post .content img[src$=".svg"] {
  width: 100%; height: auto; max-width: 1100px;
  /* Chirpy 의 이미지 래퍼가 비율을 고정해 잘라내는 것을 막는다 */
  object-fit: contain; max-height: none;
}
@media (max-width: 768px) {
  .post .content table th,
  .post .content table td { padding: 0.4rem 0.5rem; font-size: 0.86rem; word-break: keep-all; }
}
@media (max-width: 576px) {
  .post .content pre code { font-size: 0.78rem; }
}
</style>

채용 공고에 이런 문장이 있었다.

> K8S 위에서 Operator 기반 Managed Service 구축 및 개발 리딩

한 줄인데 모르는 말이 세 개다. Operator, Managed Service, 그리고 문서를 열면 반드시 나오는 `reconcile`. 검색하면 "원하는 상태와 현재 상태를 일치시키는 컨트롤 루프"라는 설명이 나오는데, 이 문장이 이미 추상적이라 와닿지 않는다.

그런데 Envoy 로 xDS 컨트롤 플레인을 직접 만들어 본 적이 있다면, 사실 이미 만들어 본 것이다. 이름만 몰랐을 뿐이다.

이 글은 그 연결을 따라간다. 먼저 익숙한 Spring 코드에서 출발해서 Operator 가 무엇을 바꾸는지 보고, CRD 와 Controller 를 정리한 다음, Envoy xDS 컨트롤 플레인을 Java 로 Operator 화하는 예제를 만든다. 마지막으로 같은 구조의 실제 구현체인 istiod 와 Strimzi 를 본다.

## 1. 이미 만들어 본 코드에서 출발한다

Envoy 를 OpenAPI Gateway 로 쓰는 상황을 가정하자. 라우팅과 RateLimit 정책은 DB 에 있고, 그걸 Envoy 에 반영해야 한다. Spring 으로 만들면 대개 이렇게 된다.

```java
@Component
@RequiredArgsConstructor
public class EnvoyConfigSyncJob {

    private final ApiRouteRepository repository;      // 정책 저장소(DB)
    private final XdsSnapshotCache snapshotCache;     // Envoy 로 push 하는 캐시
    private String lastVersion = "";

    @Scheduled(fixedDelay = 5000)
    public void sync() {
        // 1) 원하는 상태를 읽는다
        List<ApiRouteEntity> routes = repository.findAllEnabled();

        // 2) Envoy 리소스로 변환한다
        XdsSnapshot snapshot = toSnapshot(routes);

        // 3) 내용이 안 바뀌었으면 아무것도 하지 않는다
        if (snapshot.version().equals(lastVersion)) {
            return;
        }

        // 4) 바뀌었으면 밀어넣는다 → Envoy 가 받아간다
        snapshotCache.setSnapshot("gateway-node", snapshot);
        lastVersion = snapshot.version();
    }
}
```

특별할 것 없는 동기화 배치다. 5초마다 돌면서 "DB 에 선언된 정책"과 "Envoy 에 적용된 설정"을 맞춘다. 대부분의 호출은 3번에서 그냥 리턴한다. 바뀐 게 없으니까.

**이 메서드가 reconcile 이다.** Operator 가 하는 일이 이것과 다르지 않다.

![Spring @Scheduled 동기화 배치와 Kubernetes Operator 를 네 단계로 나누어 나란히 비교한 그림. 네 단계는 원하는 상태를 담는 곳, 언제 도느냐, 변환 로직, 반영이다. 첫째와 둘째 단계는 노란색으로 표시되어 바뀌는 부분임을 나타낸다. 배치에서는 직접 만든 DB 테이블에 상태를 담고 CRUD API와 검증과 권한도 직접 구현하지만, Operator 에서는 CRD 로 K8s API 서버가 저장하며 검증과 kubectl 과 RBAC 과 이력이 공짜로 따라온다. 트리거는 배치가 fixedDelay 5000 폴링인 반면 Operator 는 watch 이벤트와 주기적 재확인이다. 셋째와 넷째 단계는 청록색으로 표시되어 그대로 재사용되는 부분임을 나타내며, 정책을 Envoy 리소스로 변환하는 로직과 스냅샷을 교체해 xDS gRPC 로 Envoy 에 보내는 반영 과정이 양쪽에서 완전히 동일하다.](/assets/img/posts/k8s-operator-xds/sync-batch-vs-operator.svg){: .normal width="860" height="430" }

바뀌는 건 왼쪽 두 칸뿐이다. **정책 저장소가 DB 에서 K8s API 서버로, 트리거가 폴링에서 watch 로** 바뀐다. 변환 로직과 xDS push 는 그대로 쓴다.

그리고 저장소를 K8s 로 옮기면 따라오는 게 꽤 많다. 관리용 CRUD API 를 만들 필요가 없어지고(`kubectl apply` 가 대신한다), 입력 검증 로직을 짤 필요가 없어지고(스키마가 API 서버에서 거부한다), 권한 관리를 만들 필요가 없어지고(RBAC), 변경 이력도 생긴다. 직접 만들면 전부 내 코드가 되는 것들이다.

## 2. reconcile 이라는 단어

`reconcile` 은 "어긋난 둘을 맞춰서 일치시킨다"는 뜻이다. 사람 사이에 쓰면 화해시킨다는 말이고, 숫자에 쓰면 대조해서 맞춘다는 말이다. **은행 계좌 대조를 영어로 `bank reconciliation` 이라고 한다.** 통장 잔액과 장부 잔액이 안 맞을 때 차이를 찾아 맞추는 그 작업이다. 정산 대조 배치를 만들어 봤다면 이미 reconciliation 을 구현해 본 것이다.

그래서 K8s 의 reconcile 은 이렇게 읽으면 정확하다.

> 장부(원하는 상태)와 현실(실제 상태)을 대조해서, 현실을 장부에 맞춘다. 한 번이 아니라 계속.

![reconcile 의 동작을 나타낸 흐름도. 왼쪽 위에 장부 즉 원하는 상태가 있고 spec 으로 사용자가 replicas 3 과 timeoutSeconds 3 을 선언한다. 왼쪽 아래에 현실 즉 실제 상태가 있고 Pod 가 2개만 살아있으며 Envoy 설정은 구버전이다. 두 상태가 가운데 대조 단계로 모여 차이가 있는지 판단한다. 차이가 없으면 아무것도 하지 않고 끝나며 실제로 대부분의 호출이 여기서 끝난다. 차이가 있으면 오른쪽으로 가서 현실을 장부 쪽으로 밀어붙이는데, 부족하면 만들고 넘치면 지우고 설정이 낡았으면 새 스냅샷으로 교체한다. 그 뒤 점선 화살표로 다시 대조 단계로 돌아가 무한 반복한다. 하단에는 그래서 멱등성이 전제가 된다는 설명이 있으며, 같은 입력으로 몇 번 호출돼도 결과가 같아야 하고 이미 3개면 아무 일도 하지 않고 끝내는 것이 올바른 동작이라고 적혀 있다. 왼쪽 아래에는 루프를 깨우는 것으로 CR 변경 watch 이벤트, 관련 리소스 변경, 주기적 재확인이 나열되어 있다.](/assets/img/posts/k8s-operator-xds/reconcile-loop.svg){: .normal width="860" height="390" }

코드로 쓰면 정말 단순하다. 이름만 어렵다.

```java
void reconcile(원하는상태) {
    var 현재상태 = 실제로_조회해본다();

    if (현재상태.equals(원하는상태)) {
        return;              // 할 일 없음 — 대부분 여기서 끝난다
    }

    차이를_메꾼다();           // 부족하면 만들고, 넘치면 지우고
}
```

중요한 건 **"할 일 없음으로 끝나는 경우가 대부분"**이라는 점이다. 이 함수는 이벤트가 올 때마다, 그리고 주기적으로 계속 호출된다. 그래서 몇 번 호출돼도 안전해야 한다. 이걸 멱등성이라고 하고, reconcile 함수를 쓸 때 가장 신경 쓰는 지점이다.

명령형이 아니라 선언형이라는 점도 여기서 나온다. "Pod 를 만들어라"가 아니라 "3개인 상태를 유지해라"이기 때문에, 누가 Pod 를 하나 지워도 루프가 다음 바퀴에 되돌린다.

## 3. CRD 와 CR

이름을 풀면 절반은 끝난다.

- **CRD** = Custom Resource **Definition** → 커스텀 리소스의 **정의**, 즉 타입
- **CR** = Custom Resource → 그 정의로 만든 **실제 하나**, 즉 인스턴스

클래스와 객체, 테이블 스키마와 로우의 관계와 같다. CRD 는 Operator 를 설치할 때 한 번 등록되고, CR 은 사용자가 필요할 때마다 여러 개 만든다.

![CRD 와 CR 과 Controller 의 관계도. 왼쪽 위 CRD 는 타입을 한 번만 등록하는 것으로 kind ApiRoute 와 timeoutSeconds 의 maximum 30 같은 스키마를 담으며 정책을 API 레벨에서 강제한다. 가운데 위에는 등록하면 공짜로 생기는 것으로 REST 엔드포인트와 etcd 영속화, 스키마 검증, kubectl 명령 지원, RBAC 권한 제어, watch 변경 이벤트 스트림이 나열된다. 오른쪽 위 붉은 상자는 CRD 가 해주지 않는 것으로 실제 동작을 꼽으며, replicas 3 을 선언해도 Pod 는 한 개도 생기지 않고 etcd 에 YAML 한 장이 저장됐을 뿐이라고 설명한다. 가운데 줄에는 같은 CRD 로 만든 CR 인스턴스 세 개가 나란히 있는데 asset-query, ledger-query, stat-query 이며 각각 다른 경로와 백엔드와 RateLimit 값을 가진다. 아래쪽 노란 상자는 Controller 로, CR 을 watch 해서 reconcile 루프를 돌며 실제로 Pod 를 만들거나 외부 시스템 설정을 바꾸고, CRD 와 Controller 를 합친 것이 Operator 라고 적혀 있다. 오른쪽 아래에는 비유로 CRD 는 메뉴판에 항목을 올리기, CR 은 손님의 주문서, Controller 는 주방장이라고 정리되어 있다.](/assets/img/posts/k8s-operator-xds/crd-cr-controller.svg){: .normal width="860" height="430" }

여기서 가장 많이 헷갈리는 지점이 오른쪽 위 붉은 상자다. **CRD 만 등록해도 아무 일도 일어나지 않는다.** `replicas: 3` 을 선언했다고 Pod 가 생기지 않는다. etcd 에 YAML 한 장이 저장됐을 뿐이다.

> CRD 는 "원하는 상태를 적을 칸"을 만들어 주는 것이고, 그 칸을 읽어서 실제로 뭔가 하는 건 Controller 다.
>
> **CRD + Controller = Operator**

그러면 왜 ConfigMap 을 안 쓰고 CRD 를 쓰는가. 면접에서도 나올 법한 질문인데, 차이가 분명하다.

| | ConfigMap | CRD |
|---|---|---|
| 스키마 검증 | 없음 (문자열 맵) | API 서버가 검증하고 거부 |
| kubectl 경험 | `get cm` 후 내용을 눈으로 파싱 | 전용 타입으로 조회, 출력 컬럼 지정 |
| RBAC | ConfigMap 단위로만 | 리소스 타입 단위로 세밀하게 |
| spec/status 분리 | 없음 | status 서브리소스로 분리 |
| 버저닝 | 없음 | v1alpha1 → v1beta1 → v1 변환 지원 |

핵심은 **spec/status 분리**다. 사용자는 `spec` 만 쓰고 Controller 는 `status` 에만 쓴다. 권한도 그렇게 나눌 수 있다. 선언형 모델이 깔끔하게 성립하는 이유다.

## 4. Envoy xDS 컨트롤 플레인을 Operator 로 옮긴다

이제 1절의 배치를 Operator 로 바꿔 보자. Java 에는 fabric8 Kubernetes Client 기반의 **Java Operator SDK** 가 있다.

```xml
<dependency>
  <groupId>io.javaoperatorsdk</groupId>
  <artifactId>operator-framework</artifactId>
</dependency>
```

### 4.1 CR 을 자바 클래스로 정의한다

이 클래스가 곧 CRD 가 된다. JPA 엔티티로 DDL 을 생성하는 것과 비슷한 느낌이다.

```java
@Group("gateway.mycompany.com")
@Version("v1alpha1")
@ShortNames("ar")
public class ApiRoute extends CustomResource<ApiRouteSpec, ApiRouteStatus>
        implements Namespaced {
}
```

```java
@Data
public class ApiRouteSpec {
    private String path;                 // "/v1/assets"
    private List<String> methods;        // ["GET"]
    private Backend backend;
    private Integer timeoutSeconds = 5;
    private RateLimit rateLimit;

    @Data
    public static class Backend {
        private String service;
        private Integer port;
    }

    @Data
    public static class RateLimit {
        private Integer requestsPerUnit;
        private String unit;             // second | minute | hour
    }
}
```

```java
@Data
public class ApiRouteStatus {
    private Boolean accepted;
    private String envoyPushedAt;
    private String message;
}
```

빌드하면 애노테이션 프로세서가 CRD YAML 을 만들어 준다. 생성된 스키마에는 이런 제약을 넣어 둘 수 있다.

```yaml
timeoutSeconds:
  type: integer
  default: 5
  maximum: 30        # ← 300초를 선언하면 API 서버가 거부한다
```

Controller 코드에 검증을 넣는 것보다 훨씬 깔끔하다. **플랫폼의 정책을 API 레벨에서 강제하는 것**이고, 잘못된 선언이 애초에 저장되지 않는다.

### 4.2 사용자가 쓰는 것은 이게 전부다

```yaml
apiVersion: gateway.mycompany.com/v1alpha1
kind: ApiRoute
metadata:
  name: asset-query
spec:
  path: /v1/assets
  methods: [GET]
  backend:
    service: asset-api
    port: 8080
  timeoutSeconds: 3
  rateLimit:
    requestsPerUnit: 100
    unit: second
```

```console
$ kubectl apply -f asset-query.yaml
$ kubectl get ar
NAME          PATH          BACKEND     ACCEPTED
asset-query   /v1/assets    asset-api   true
```

listener, filter chain, cluster 같은 Envoy 용어가 한 번도 나오지 않는다. **사용자는 Envoy 를 몰라도 되고, 게이트웨이 담당자에게 요청할 필요도 없다.** 이 지점이 나중에 "매니지드 서비스"라고 부르는 것의 실체다.

### 4.3 Reconciler 를 구현한다

1절의 `@Scheduled` 메서드가 여기로 옮겨 온다.

```java
@ControllerConfiguration
@RequiredArgsConstructor
public class ApiRouteReconciler implements Reconciler<ApiRoute> {

    private final KubernetesClient client;
    private final XdsSnapshotCache snapshotCache;   // 기존에 만든 것 그대로

    @Override
    public UpdateControl<ApiRoute> reconcile(ApiRoute resource, Context<ApiRoute> context) {

        // 1) 하나가 아니라 "전체"를 읽는다  ← 가장 중요한 선택
        List<ApiRoute> allRoutes = client.resources(ApiRoute.class)
                .inAnyNamespace()
                .list()
                .getItems()
                .stream()
                .filter(ar -> ar.getMetadata().getDeletionTimestamp() == null)
                .toList();

        // 2) Envoy 리소스로 변환한다 — 기존 로직 재사용
        XdsSnapshot snapshot = toSnapshot(allRoutes);

        // 3) 스냅샷을 통째로 교체한다
        snapshotCache.setSnapshot("gateway-node", snapshot);

        // 4) status 기록
        ApiRouteStatus status = new ApiRouteStatus();
        status.setAccepted(true);
        status.setEnvoyPushedAt(Instant.now().toString());
        resource.setStatus(status);

        return UpdateControl.patchStatus(resource);
    }

    private XdsSnapshot toSnapshot(List<ApiRoute> routes) {
        List<Route> envoyRoutes = new ArrayList<>();
        List<Cluster> clusters = new ArrayList<>();

        for (ApiRoute ar : routes) {
            ApiRouteSpec spec = ar.getSpec();
            String clusterName = "%s_%s_%d".formatted(
                    ar.getMetadata().getNamespace(),
                    spec.getBackend().getService(),
                    spec.getBackend().getPort());

            envoyRoutes.add(Route.newBuilder()
                    .setMatch(RouteMatch.newBuilder().setPrefix(spec.getPath()))
                    .setRoute(RouteAction.newBuilder()
                            .setCluster(clusterName)
                            .setTimeout(Durations.fromSeconds(spec.getTimeoutSeconds())))
                    .build());

            clusters.add(buildCluster(clusterName, spec));
        }

        // 버전은 내용의 해시로 — 내용이 같으면 버전도 같다
        String version = DigestUtils.sha256Hex(
                envoyRoutes.toString() + clusters.toString());

        return XdsSnapshot.create(version, clusters, envoyRoutes);
    }
}
```

등록은 이렇게 한다.

```java
@Bean
public Operator operator(ApiRouteReconciler reconciler) {
    Operator operator = new Operator();
    operator.register(reconciler);
    operator.start();
    return operator;
}
```

이 Spring Boot 앱을 컨테이너로 만들어 K8s 에 Deployment 로 띄우면, 그게 Operator 다.

![ApiRoute CR 하나가 Envoy 설정이 되기까지의 전체 경로를 보여주는 구조도. 왼쪽 위에서 사용자가 kind ApiRoute 와 path 와 backend 만 선언하며 Envoy 를 몰라도 된다. 이것이 K8s API Server 로 apply 되어 스키마 검증을 거쳐 etcd 에 저장되고 RBAC 과 변경 이력이 붙으며, 정책 저장소 역할을 API 서버가 대신한다. 오른쪽의 Controller 는 xDS 컨트롤 플레인 역할을 하며 watch 로 변경을 받아 다섯 단계를 수행한다. ApiRoute 를 하나가 아니라 전체 목록으로 읽고, Envoy 리소스인 Route 와 Cluster 와 Listener 로 변환하고, 버전을 내용의 SHA 해시로 만들고, 스냅샷을 통째로 교체하며 부분 수정하지 않고, status 에 accepted 와 pushedAt 을 기록한다. 전체 재구성이므로 자동으로 멱등이며 삭제 처리도 공짜로 된다. 왼쪽 가운데에는 corev1.Endpoints 가 있는데 백엔드 Pod 가 뜨고 죽는 것은 CR 과 무관하게 일어나므로 이것도 watch 대상이며 EDS 를 갱신한다. Controller 는 xDS gRPC 스트림으로 아래쪽 Envoy 데이터 플레인에 전달하고, Envoy 는 LDS 리스너와 RDS 라우트와 CDS 클러스터와 EDS 엔드포인트를 받아 자기 설정을 교체하며 설정 파일 재배포도 프로세스 재시작도 없다. 왼쪽 아래에서 클라이언트 트래픽이 들어와 RateLimit 과 timeout 이 적용된 뒤 백엔드로 프록시된다. 맨 아래에는 직접 만든 컨트롤 플레인과 달라지는 지점은 저장소와 트리거 두 칸뿐이며 변환과 push 는 그대로 쓴다는 결론이 있다.](/assets/img/posts/k8s-operator-xds/apiroute-xds.svg){: .normal width="860" height="440" }

### 4.4 이 예제에서 배울 설계 포인트

**변경분 적용이 아니라 전체 재구성.** CR 하나가 바뀌었다고 그 route 만 고치려 하면 상태 추적이 복잡해진다. 매번 전체 목록을 읽어 스냅샷을 통째로 다시 만들고 교체하면 자동으로 멱등해진다. xDS 가 애초에 state-of-the-world 방식이라 궁합도 맞는다.

**버전은 내용 해시로.** 타임스탬프나 카운터로 두면 내용이 안 바뀌어도 Envoy 가 설정을 다시 받는다. 내용 해시로 두면 변화가 없을 때 push 가 일어나지 않는다. 멱등성을 버전 전략으로 구현하는 셈이다.

**CR 외의 것도 watch 해야 한다.** 백엔드 Pod 가 뜨고 죽는 건 ApiRoute CR 과 무관하게 일어난다. 그래도 EDS 를 갱신해야 하므로 Endpoints 도 watch 대상이다. 원하는 상태의 입력이 여러 소스에서 온다는 게 실제 Operator 의 현실이다.

**삭제 처리.** CR 이 삭제되면 route 도 사라져야 하는데, 전체 재구성 방식에서는 자동으로 해결된다. 삭제된 CR 은 목록에 안 나오니까. 반대로 외부 시스템에 흔적을 남기는 Operator 라면 finalizer 가 필요해진다.

**무엇을 노출하고 무엇을 감출지.** `timeoutSeconds` 는 노출했고 filter chain 은 감췄다. `maximum: 30` 으로 상한도 걸었다. 이 선이 곧 플랫폼이 책임지는 범위다.

## 5. 실제 사례 ① istiod

같은 구조의 가장 유명한 구현체가 Istio 다. 사용자는 `VirtualService` 같은 CRD 를 선언하고, 컨트롤 플레인인 istiod 가 그걸 Envoy 설정으로 번역해 사이드카에 내려보낸다. 앞의 ApiRoute 예제와 골격이 같다.

![istiod 의 내부 구성과 설정 전달 경로를 보여주는 구조도. 왼쪽 입력에는 사용자가 선언하는 Istio CRD 로 VirtualService, DestinationRule, Gateway, ServiceEntry, AuthorizationPolicy 가 있고, 그 아래 K8s 기본 리소스로 Service 와 Endpoints 가 있으며 Pod 가 뜨고 죽는 것도 입력이 된다. 이들을 watch 하는 가운데 istiod 는 예전의 Pilot 과 Citadel 과 Galley 가 한 바이너리로 합쳐진 것으로, 내부에 세 단계가 있다. 첫째 Config Controller 가 watch 이벤트를 받아 내부 모델로 변환하고, 둘째 기본 100밀리초의 debounce 로 롤아웃 중 이벤트 폭주를 한 번의 push 로 묶으며, 셋째 PushContext 를 구성하고 xDS 를 생성하는데 match 규칙 평가와 트래픽 정책 적용과 권한 규칙 반영을 거쳐 프록시별로 필요한 리소스만 만들어내는 가장 CPU 를 많이 쓰는 단계이고 이것이 앞 예제의 toSnapshot 메서드에 해당한다. 오른쪽에는 무엇이 무엇으로 바뀌는지 표가 있는데 Gateway 는 LDS 리스너로, VirtualService 는 RDS 라우트로, DestinationRule 은 CDS 클러스터로, Endpoints 는 EDS 엔드포인트로, 인증서 회전은 SDS 시크릿으로 변환되며 사용자는 Istio 용어로 쓰고 Envoy 용어는 istiod 가 만든다. istiod 는 ADS gRPC 스트림으로 아래쪽 Envoy 사이드카에 전달하며 프록시마다 스트림을 하나씩 유지하고, kubectl apply 부터 Envoy 반영까지 보통 1초에서 5초가 걸린다. 왼쪽 아래 붉은 상자는 용어 주의로, istiod 는 보통 Operator 라 부르지 않고 컨트롤 플레인이라 부르지만 CRD 를 watch 해 현실을 수렴시키는 동작은 정확히 같은 패턴이며, IstioOperator CRD 는 별개로 Istio 자체의 설치와 수명주기용이고 지금은 helm 이나 istioctl 로 대체됐다고 적혀 있다.](/assets/img/posts/k8s-operator-xds/istiod.svg){: .normal width="860" height="460" }

흐름을 글로 쓰면 이렇다. `kubectl apply` 로 VirtualService 를 저장하면 API 서버가 etcd 에 쓰고, istiod 의 Config Controller 가 watch 이벤트를 받아 내부 모델로 변환한 뒤 xDS 서버에 알린다. xDS 서버는 곧바로 보내지 않고 잠깐 기다렸다가(debounce) 변경들을 묶어서 처리한다. 그 다음 영향받는 프록시를 추려 각각에 필요한 설정을 만들어 gRPC 스트림으로 내려보낸다. 적용까지 보통 몇 초다.

직접 만든 컨트롤 플레인과 비교하면 재미있는 지점이 몇 개 있다.

**debounce 는 폴링이 사라지면서 필요해진 것이다.** 5초 폴링 방식에서는 그 사이의 변경이 자연스럽게 묶였다. watch 로 바꾸면 이벤트가 오는 족족 반응하게 되는데, 롤아웃 중에는 Endpoints 변경이 쏟아진다. 그래서 짧은 시간 동안 모아서 한 번에 처리하는 장치가 들어간다. **이벤트 기반으로 가면 반드시 만나는 문제**다.

**추상 수준이 한 겹 더 있다.** 사용자는 Istio 용어로 쓰고 Envoy 용어는 istiod 가 만든다. ApiRoute 예제에서 `path` 와 `backend` 만 노출하고 cluster 이름을 내부에서 조합했던 것과 같은 설계다.

**용어는 구분해 두는 게 좋다.** istiod 를 보통 Operator 라고 부르지는 않는다. 컨트롤 플레인이라고 부른다. 다만 CRD 를 watch 해서 현실을 수렴시키는 동작은 정확히 같은 패턴이다. 한편 `IstioOperator` 라는 CRD 가 따로 있었는데 그건 Istio 자체의 설치와 수명주기 관리용이고, 지금은 helm 이나 istioctl 쪽으로 정리됐다. 이름이 겹쳐서 헷갈리기 쉬운 부분이다.

## 6. 실제 사례 ② Strimzi

Kafka 를 K8s 위에서 운영하는 Operator 다. istiod 와 같은 패턴이면서, **현실을 바꾸는 손이 다르다**는 점에서 좋은 대조가 된다.

사용자는 `Kafka` 리소스 하나와 `KafkaNodePool` 리소스를 선언하면 된다. 브로커용과 KRaft 컨트롤러용으로 노드 풀을 나누는 구성이 기본이다. 노드 풀은 `strimzi.io/cluster` 레이블로 어느 Kafka 클러스터에 속하는지 가리키고, 설정을 지정하지 않으면 Kafka 리소스에서 상속받되 양쪽에 다 있으면 노드 풀 쪽이 우선한다. **상속과 오버라이드 규칙까지 API 설계에 들어가 있다.**

![Strimzi 의 구성과 동작을 보여주는 구조도. 왼쪽에 사용자가 쓰는 CR 세 가지가 있다. 첫째 Kafka 와 KafkaNodePool 은 version 과 listeners 와 storage 와 replicas 와 roles 를 담으며 클러스터 공통 설정은 Kafka 에 노드별 설정은 NodePool 이 우선한다. 둘째 KafkaTopic 은 partitions 와 replicas 를 담으며 토픽을 Git 으로 관리하게 된다. 셋째 KafkaUser 는 authentication 과 ACL 을 담으며 CR 하나로 사용자와 권한과 인증정보가 함께 처리된다. 가운데에는 두 Operator 가 있다. Cluster Operator 는 클러스터 생성과 확장과 업그레이드, 인증서 발급과 자동 갱신을 맡으며 reconcile 로 계속 상태를 맞춘다. Entity Operator 는 Topic Operator 와 User Operator 로 구성되어 Kafka Admin API 를 호출하므로 kafka-topics 스크립트에 접속할 일이 없어진다. 오른쪽 위에는 Operator 가 만들어내는 K8s 리소스로 StrimziPodSet 이 Pod 를 만들고 이는 StatefulSet 대신 자체 리소스를 만들어 쓴 것이며, PVC 는 storage 선언을 해석해 Pod 마다 생성되고, Service 는 bootstrap 과 Headless 인 brokers 가 있고, Secret 은 cluster-ca 와 clients-ca 와 브로커 인증서이며, ConfigMap 은 server.properties 와 메트릭 설정이다. node.id 와 쿼럼 투표자 목록도 자동 계산되며 사용자는 이 중 어느 것도 직접 쓰지 않았고 StrimziPodSet 은 내부용이라 손대면 안 된다. 오른쪽 아래에는 실제 Kafka 클러스터 내부 상태로 토픽과 파티션과 ACL 과 사용자가 있으며 K8s 가 모르는 영역이라 Admin API 로 직접 맞춘다. 하단 왼쪽에는 코드로 옮겨진 운영 지식이 정리되어 있는데, 업그레이드는 컨트롤러에서 브로커 순으로 한 번에 한 대씩 하며 ISR 회복을 기다리고 프로토콜 버전을 단계적으로 전환하고, 인증서는 만기 전에 갱신하고 해당 Pod 만 순차 재시작하며 아무도 요청하지 않았는데 하는 이유는 루프가 계속 돌기 때문이고, 컨트롤러 역할 노드 풀은 쿼럼 제약으로 스케일링이 불가능하며 잘못된 선언을 API 레벨에서 막는 것도 역할이다. 하단 오른쪽 붉은 상자에는 자동화하지 않은 것도 설계 판단이라는 내용이 있는데, 브로커를 3에서 5로 늘리면 Pod 와 PVC 와 인증서는 늘어나지만 기존 파티션은 그대로 남아 데이터가 따라가지 않으므로 재분배는 KafkaRebalance CR 로 따로 선언하게 해두었으며, 증설과 재분배를 별개 관심사로 분리한 것은 무엇을 자동화하고 무엇은 사용자가 의도적으로 결정하게 둘지의 선택이라고 적혀 있다.](/assets/img/posts/k8s-operator-xds/strimzi.svg){: .normal width="860" height="470" }

여기서 눈여겨볼 게 세 가지다.

**사용자용 API 와 내부 리소스가 분리되어 있다.** `KafkaNodePool` 은 사용자가 직접 만들고 관리하는 리소스지만, `StrimziPodSet` 은 Strimzi 가 내부적으로만 쓰며 손대면 안 되는 리소스다. 잘 설계된 Operator 의 특징이다. 참고로 StrimziPodSet 은 StatefulSet 이 하던 Pod 관리를 대체하려고 만든 것이다. **StatefulSet 의 롤링 방식이 Kafka 에 맞지 않아 자기만의 Pod 관리 리소스를 만들어 버린 것**인데, 운영 지식이 코드가 된 가장 극명한 예다.

**진짜 가치는 변경할 때 나온다.** 클러스터를 처음 띄우는 건 Helm 으로도 된다. Operator 의 값은 그 이후다. `version` 만 올리면 컨트롤러와 브로커를 순서대로, 한 번에 한 대씩, ISR 이 회복될 때까지 기다리며 롤링한다. 중간에 프로토콜 버전과 메타데이터 버전 전환까지 단계적으로 처리한다. Kafka 업그레이드를 손으로 해본 적이 있다면 이 한 줄이 얼마나 많은 걸 숨기는지 알 것이다. 인증서도 아무도 요청하지 않았는데 만기 전에 갱신하고 필요한 Pod 만 순차 재시작한다. **루프가 계속 돌기 때문에 가능한 일**이다.

**자동화하지 않은 것도 판단이다.** 브로커를 3개에서 5개로 늘리면 Pod 와 PVC 와 인증서는 늘어나지만 기존 파티션은 그대로 남는다. 데이터는 따라가지 않는다. 그래서 재분배는 `KafkaRebalance` CR 로 따로 선언하게 되어 있다. 증설과 재분배를 별개 관심사로 분리한 것이다. 한편 컨트롤러 역할을 포함한 노드 풀은 스케일링 자체가 막혀 있다. Raft 쿼럼 특성 때문인데, **잘못된 선언을 API 레벨에서 거부하는 것도 Operator 의 역할**이다.

## 7. 두 사례를 나란히 놓으면

같은 패턴인데 "현실을 바꾸는 손"이 다르다. 이 축으로 보면 Operator 의 범위가 분명해진다.

| | istiod | Strimzi |
|---|---|---|
| 입력 | Istio CRD + Service/Endpoints | Kafka · KafkaNodePool · KafkaTopic · KafkaUser |
| 변환 결과 | xDS 리소스 (LDS/RDS/CDS/EDS/SDS) | K8s 리소스 + Kafka 내부 상태 |
| 반영 수단 | gRPC 스트림으로 프록시에 push | 리소스를 만들고 Admin API 를 호출 |
| 상태를 가진 쪽 | Envoy 프로세스의 메모리 | PVC 에 담긴 데이터, 토픽, ACL |
| 어려운 지점 | 변경 폭주 제어, 프록시별 설정 범위 | 순서 있는 롤링, 쿼럼, 데이터 이동 |
| 공통점 | **선언된 상태를 런타임에 지속 수렴시킨다** | 같음 |

직접 만든 xDS 컨트롤 플레인은 왼쪽 열과 같은 종류다. 저장소를 CRD 로 바꾸고 폴링을 watch 로 바꾸면 그대로 istiod 의 축소판이 된다.

## 8. 그래서 "Operator 기반 Managed Service" 란

여기까지 오면 처음의 공고 문장이 다르게 읽힌다. 이건 기술 패턴 이야기가 아니라 **서비스 제공 모델** 이야기다.

AWS 에서 RDS 를 쓸 때 사용자는 "MySQL 8.0, 레플리카 2대"를 고르면 끝이다. 백업과 패치와 페일오버는 플랫폼이 책임진다. 사용자는 DB 전문가가 될 필요가 없다. 이걸 폐쇄망이나 사내 클러스터 안에 직접 만드는 일이 Operator 기반 매니지드 서비스다. 현업 개발팀이 DB 든 Kafka 든 게이트웨이 라우팅이든 **티켓을 끊지 않고 셀프서비스로 받아 쓰게** 만드는 것이고, 그 구현 수단이 Operator다.

두 층을 구분하면 이렇게 된다.

| | 기술 패턴 | 서비스 제공 모델 |
|---|---|---|
| 무엇 | CRD + reconcile | 플랫폼 엔지니어링 |
| 관심사 | 멱등성, watch, 수렴 | 어떤 워크로드를 상품화할지, 어디까지 자동화할지 |
| 핵심 질문 | reconcile 을 어떻게 구현하나 | 고객이 무엇을 직접 하지 않게 만들 것인가 |

그리고 설계의 핵심 판단은 늘 같은 질문으로 돌아온다.

> **무엇을 자동화하고, 무엇은 사용자가 의도적으로 선언하게 둘 것인가.**

Strimzi 가 증설은 자동화하고 파티션 재분배는 분리한 것, ApiRoute 예제에서 timeout 은 열고 상한은 건 것, istiod 가 Envoy 용어를 감춘 것이 전부 같은 질문에 대한 답이다. 게이트웨이에 RateLimit 을 붙이면서 "어디까지 플랫폼이 강제하고 어디부터 소비자가 고르게 둘지" 고민해 본 적이 있다면, 이미 이 판단을 해본 것이다.

## 9. 정리

- **reconcile** 은 장부와 현실을 대조해 현실을 맞추는 일이고, 루프로 계속 돌기 때문에 멱등성이 전제다. `@Scheduled` 동기화 배치를 만들어 봤다면 이미 구현해 본 구조다.
- **CRD** 는 K8s API 서버에 타입과 스키마를 등록하는 것, **CR** 은 그 타입의 인스턴스, **Controller** 는 그 CR 을 보고 현실을 맞추는 쪽이다. CRD 만으로는 아무 일도 일어나지 않는다.
- **Operator = CRD + Controller.** K8s 밖의 도구가 아니라 컨트롤 플레인의 연장이다.
- Envoy **xDS 컨트롤 플레인을 직접 만들었다면** Operator 와 같은 문제를 이미 풀어 본 것이다. 전체 재구성이냐 델타냐, 버전을 어떻게 매기느냐, 무엇을 노출하느냐 같은 판단이 그대로 겹친다.
- **istiod 와 Strimzi** 는 같은 패턴의 두 얼굴이다. 한쪽은 프록시에 push 하고, 다른 한쪽은 리소스를 만들고 Admin API 를 호출한다.
- "Operator 기반 매니지드 서비스"는 결국 **운영 지식을 사람이 아니라 플랫폼에 넣고, 소비자에게는 단순한 인터페이스만 남기는 일**이다.

직접 감을 잡고 싶다면 kubebuilder 든 Java Operator SDK 든 CRD 하나 만들어서 reconcile 에 로그만 찍어 보면 된다. CR 을 한 번 apply 했는데 reconcile 이 두세 번 호출되는 걸 보고 나면 "그래서 멱등해야 하는구나"가 머리가 아니라 손으로 이해된다.
