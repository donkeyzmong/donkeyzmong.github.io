---
title: "Kubernetes Operator 를 Envoy xDS 로 이해하기 - CRD, reconcile, 그리고 istiod 와 Strimzi"
date: 2026-12-02 11:00:00 +0900
categories: [Backend, Kubernetes]
tags: [kubernetes, operator, crd, reconcile, envoy, xds, istio, strimzi, java, control-plane]
description: Operator 문서를 열면 반드시 나오는 reconcile 을 xDS 컨트롤 플레인과 비교해 정리하고, Envoy 라우팅을 CRD 로 다루는 예제와 istiod · Strimzi 두 구현체를 살펴본다.
permalink: /posts/k8s-operator-and-envoy-xds/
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

Kubernetes Operator 문서를 열면 반드시 이 문장이 나온다.

> 원하는 상태와 현재 상태를 일치시키는 컨트롤 루프

설명 자체가 이미 추상적이라 잘 와닿지 않는다. 그런데 Envoy 의 xDS 컨트롤 플레인을 알고 있다면 이야기가 달라진다. 설정을 파일에 박아 두고 재시작하는 대신 런타임에 지속적으로 내려보낸다는 발상이 양쪽에 똑같이 깔려 있기 때문이다.

이 글은 그 접점을 따라간다. xDS 컨트롤 플레인과 Operator 가 어디까지 같고 어디서 갈라지는지 본 다음, CRD 와 Controller 를 정리하고, Envoy 라우팅을 CRD 로 다루는 예제를 Java 로 만든다. 마지막으로 같은 패턴의 실제 구현체인 **istiod** 와 **Strimzi** 를 본다.

## 1. 같은 모델, 다른 트리거

xDS 컨트롤 플레인의 전형적인 구성은 이렇다. 어드민 화면이나 백오피스 같은 클라이언트가 API 를 호출하면, 컨트롤 플레인이 정책 저장소를 갱신하고(LDS · RDS · CDS · EDS) 그 호출 흐름 안에서 곧바로 Envoy 에 push 한다. 변경 지점이 명확하고, 지연이 짧고, 추적하기도 쉽다.

Operator 는 방향이 반대다. 아무도 명령하지 않는다. CR 에 적힌 상태와 현실을 계속 대조하다가 어긋나면 맞춘다.

![xDS 컨트롤 플레인과 Kubernetes Operator 를 나란히 비교한 그림. 왼쪽은 호출로 전파하는 xDS 컨트롤 플레인으로 edge-triggered 즉 변화의 순간에 반응하는 방식이다. 어드민이나 백오피스 클라이언트에서 운영자가 화면에서 정책을 바꾸고 API 를 호출하면, xDS 서버가 DB 를 갱신하고 그 호출 흐름 안에서 곧바로 push 하며, 변경 지점이 명확하고 지연이 짧다. Envoy 는 받은 설정으로 교체하며 재시작이 없다. 오른쪽은 Kubernetes Operator 로 level-triggered 즉 상태를 계속 확인하는 방식이다. 사용자는 원하는 상태를 CR 에 선언해 두는 것으로 끝이고, Controller 가 CR 의 상태와 현실을 대조해 어긋나 있으면 맞추고 같으면 아무것도 하지 않으며, 아무도 명령하지 않아도 계속 돈다. 점선 화살표가 대조 단계로 되돌아가 루프를 이룬다. 하단 왼쪽 붉은 상자는 놓친 순간은 놓친 채로 남는다는 내용으로, push 가 실패하거나 이벤트가 유실되면 다음 호출이 올 때까지 어긋나 있고 되돌리려면 클라이언트가 다시 호출해야 한다고 설명한다. 하단 오른쪽 상자는 다음 바퀴에 저절로 복구된다는 내용으로, 한 번 실패해도 루프가 또 대조하므로 결국 맞춰지고 누가 Pod 를 지우거나 설정을 손으로 바꿔도 되돌아오며, 대신 멱등성과 전체 재구성이 필수가 된다고 설명한다.](/assets/img/posts/k8s-operator-xds/edge-vs-level.svg){: .normal width="860" height="450" }

이 차이를 부르는 이름이 있다.

| | 호출로 전파하는 컨트롤 플레인 | Kubernetes Operator |
|---|---|---|
| 변경의 출발점 | 클라이언트의 API 호출 (명령형) | CR 선언 (선언형) |
| 원하는 상태 보관 | 직접 만든 저장소 | CRD (etcd) |
| 반영 시점 | 호출 처리 중 즉시 push | 루프가 대조한 뒤 수렴 |
| 트리거 성격 | **edge-triggered** | **level-triggered** |
| push 가 실패하면 | 다음 호출까지 어긋난 채로 남음 | 다음 바퀴에 저절로 복구 |
| 되돌리는 주체 | 클라이언트가 다시 호출해야 함 | 아무도 개입하지 않아도 됨 |

쿠버네티스가 굳이 level-triggered 를 택한 이유가 마지막 두 줄에 있다. 이벤트는 유실되고, 프로세스는 재시작하고, 네트워크는 끊긴다. **변화의 순간에만 반응하는 시스템은 그 순간을 놓치면 영원히 어긋나 있게 된다.** 상태를 계속 확인하는 쪽은 한 번 실패해도 다음 바퀴에 회복한다.

대신 비용이 따라온다. 루프가 계속 도니까 같은 작업이 몇 번이고 다시 실행되고, 그래서 멱등성이 필수가 된다. 아래에서 계속 나올 이야기다.

## 2. reconcile 이라는 단어

`reconcile` 은 "어긋난 둘을 맞춰서 일치시킨다"는 뜻이다. 사람 사이에 쓰면 화해시킨다는 말이고, 숫자에 쓰면 대조해서 맞춘다는 말이다. **은행 계좌 대조를 영어로 `bank reconciliation` 이라고 한다.** 통장 잔액과 장부 잔액이 안 맞을 때 차이를 찾아 맞추는 그 작업이다. 정산 대조 배치를 떠올리면 가깝다.

그래서 K8s 의 reconcile 은 이렇게 읽으면 정확하다.

> 장부(원하는 상태)와 현실(실제 상태)을 대조해서, 현실을 장부에 맞춘다. 한 번이 아니라 계속.

![reconcile 의 동작을 나타낸 흐름도. 왼쪽 위에 장부 즉 원하는 상태가 있고 spec 으로 사용자가 replicas 3 과 timeoutSeconds 3 을 선언한다. 왼쪽 아래에 현실 즉 실제 상태가 있고 Pod 가 2개만 살아있으며 Envoy 설정은 구버전이다. 두 상태가 가운데 대조 단계로 모여 차이가 있는지 판단한다. 차이가 없으면 아무것도 하지 않고 끝나며 실제로 대부분의 호출이 여기서 끝난다. 차이가 있으면 오른쪽으로 가서 현실을 장부 쪽으로 밀어붙이는데, 부족하면 만들고 넘치면 지우고 설정이 낡았으면 새 스냅샷으로 교체한다. 그 뒤 점선 화살표로 다시 대조 단계로 돌아가 무한 반복한다. 하단에는 그래서 멱등성이 전제가 된다는 설명이 있으며, 같은 입력으로 몇 번 호출돼도 결과가 같아야 하고 이미 3개면 아무 일도 하지 않고 끝내는 것이 올바른 동작이라고 적혀 있다. 왼쪽 아래에는 루프를 깨우는 것으로 CR 변경 watch 이벤트, 관련 리소스 변경, 주기적 재확인이 나열되어 있다.](/assets/img/posts/k8s-operator-xds/reconcile-loop.svg){: .normal width="860" height="390" }

코드로 쓰면 단순하다. 이름만 어렵다.

```java
void reconcile(원하는상태) {
    var 현재상태 = 실제로_조회해본다();

    if (현재상태.equals(원하는상태)) {
        return;              // 할 일 없음 — 대부분 여기서 끝난다
    }

    차이를_메꾼다();           // 부족하면 만들고, 넘치면 지우고
}
```

중요한 건 **"할 일 없음으로 끝나는 경우가 대부분"**이라는 점이다. 이 함수는 이벤트가 올 때마다, 그리고 주기적으로 계속 호출된다.

명령형이 아니라 선언형이라는 성질도 여기서 나온다. "Pod 를 만들어라"가 아니라 "3개인 상태를 유지해라"이기 때문에, 누가 Pod 를 하나 지워도 루프가 다음 바퀴에 되돌린다.

## 3. CRD 와 CR

이름을 풀면 절반은 끝난다.

- **CRD** = Custom Resource **Definition** → 커스텀 리소스의 **정의**, 즉 타입
- **CR** = Custom Resource → 그 정의로 만든 **실제 하나**, 즉 인스턴스

클래스와 객체, 테이블 스키마와 로우의 관계와 같다. CRD 는 Operator 를 설치할 때 한 번 등록되고, CR 은 사용자가 필요할 때마다 여러 개 만든다.

![CRD 와 CR 과 Controller 의 관계도. 왼쪽 위 CRD 는 타입을 한 번만 등록하는 것으로 kind ApiRoute 와 timeoutSeconds 의 maximum 30 같은 스키마를 담으며 정책을 API 레벨에서 강제한다. 가운데 위에는 등록하면 공짜로 생기는 것으로 REST 엔드포인트와 etcd 영속화, 스키마 검증, kubectl 명령 지원, RBAC 권한 제어, watch 변경 이벤트 스트림이 나열된다. 오른쪽 위 붉은 상자는 CRD 가 해주지 않는 것으로 실제 동작을 꼽으며, replicas 3 을 선언해도 Pod 는 한 개도 생기지 않고 etcd 에 YAML 한 장이 저장됐을 뿐이라고 설명한다. 가운데 줄에는 같은 CRD 로 만든 CR 인스턴스 세 개가 나란히 있는데 asset-query, ledger-query, stat-query 이며 각각 다른 경로와 백엔드와 RateLimit 값을 가진다. 아래쪽 노란 상자는 Controller 로, CR 을 watch 해서 reconcile 루프를 돌며 실제로 Pod 를 만들거나 외부 시스템 설정을 바꾸고, CRD 와 Controller 를 합친 것이 Operator 라고 적혀 있다. 오른쪽 아래에는 비유로 CRD 는 메뉴판에 항목을 올리기, CR 은 손님의 주문서, Controller 는 주방장이라고 정리되어 있다.](/assets/img/posts/k8s-operator-xds/crd-cr-controller.svg){: .normal width="860" height="430" }

가장 많이 헷갈리는 지점이 오른쪽 위 붉은 상자다. **CRD 만 등록해도 아무 일도 일어나지 않는다.** `replicas: 3` 을 선언했다고 Pod 가 생기지 않는다. etcd 에 YAML 한 장이 저장됐을 뿐이다.

> CRD 는 "원하는 상태를 적을 칸"을 만들어 주는 것이고, 그 칸을 읽어서 실제로 뭔가 하는 건 Controller 다.
>
> **CRD + Controller = Operator**

그러면 왜 ConfigMap 을 안 쓰고 CRD 를 쓰는가. 차이가 분명하다.

| | ConfigMap | CRD |
|---|---|---|
| 스키마 검증 | 없음 (문자열 맵) | API 서버가 검증하고 거부 |
| kubectl 경험 | `get cm` 후 내용을 눈으로 파싱 | 전용 타입으로 조회, 출력 컬럼 지정 |
| RBAC | ConfigMap 단위로만 | 리소스 타입 단위로 세밀하게 |
| spec/status 분리 | 없음 | status 서브리소스로 분리 |
| 버저닝 | 없음 | v1alpha1 → v1beta1 → v1 변환 지원 |

핵심은 **spec/status 분리**다. 사용자는 `spec` 만 쓰고 Controller 는 `status` 에만 쓴다. 권한도 그렇게 나눌 수 있다. 선언형 모델이 깔끔하게 성립하는 이유다.

Operator 가 K8s 밖의 도구가 아니라는 점도 짚어 둘 만하다. 쿠버네티스 자체가 컨트롤러 덩어리다. Deployment 를 만들면 Deployment Controller 가 ReplicaSet 을, ReplicaSet Controller 가 Pod 를, 스케줄러가 노드 배정을 맡는다. 컨트롤러들은 서로를 호출하지 않고 각자 API 서버만 본다. **Operator 는 이 구조에 내 컨트롤러를 하나 더 끼우는 것**이고, 그래서 컨트롤 플레인의 연장이라고 부른다.

## 4. Controller 는 무엇을 보고 있는가

여기서 거의 모두가 같은 질문을 한다. **"그러면 Controller 가 etcd 를 계속 polling 하고 있는 건가?"**

둘 다 아니다. **polling 이 아니고, etcd 도 아니다.**

![Controller 와 kube-apiserver 와 etcd 의 관계도. 왼쪽 Operator Controller 는 Informer 와 reconcile 로 구성되며 etcd 주소나 인증서를 알 필요가 없다. 가운데 kube-apiserver 는 인증과 인가와 admission, 스키마 검증과 watch cache 를 담당하며 모든 요청이 지나는 단일 관문이다. Controller 는 apiserver 에 list 와 watch 요청을 보내고 apiserver 는 이벤트 스트림을 돌려주는데 이는 polling 이 아니라 push 다. 오른쪽 etcd 는 유일한 영속 저장소이며 apiserver 만 접근하고 컨트롤러는 직접 보지 못한다. 아래쪽에는 kubectl 이 같은 REST API 를 쓰는 또 하나의 클라이언트로, kubelet 과 scheduler 도 apiserver 만 본다는 점과, RBAC 가 없으면 403 이며 list 와 watch 권한이 필수라는 점이 표시되어 있다. 하단에는 컨트롤러끼리도 서로를 호출하지 않고 각자 apiserver 만 보기 때문에 느슨하게 결합된다고 적혀 있다.](/assets/img/posts/k8s-operator-xds/controller-apiserver-etcd.svg){: .normal width="860" height="420" }

**etcd 와 말하는 것은 apiserver 하나뿐이다.** 보안과 일관성 설계상 엄격한 규칙이고, 그래서 Operator 는 etcd 엔드포인트나 인증서를 알 필요가 전혀 없다. 앞 절 마지막에서 "컨트롤러들은 각자 API 서버만 본다"고 한 것이 이 구조다.

그리고 `kubectl` 도 특별한 존재가 아니다. **Controller 와 똑같은 REST API 를 쓰는 또 하나의 클라이언트**다. 지워도 클러스터는 정상 동작한다.

### 4.1 Informer — list 한 번, 그 뒤로는 watch

`controller-runtime` 이든 Java Operator SDK 든 내부에 Informer 가 붙는다. 동작은 네 단계다.

**1) LIST — 최초 1회**

```text
GET /apis/example.com/v1/namespaces/default/apiroutes?resourceVersion=0

200 OK
{
  "kind": "ApiRouteList",
  "metadata": { "resourceVersion": "84213" },
  "items": [ { "metadata": { "name": "asset-query" }, "spec": { ... } } ]
}
```

**2) WATCH — 그 이후 계속**

```text
GET /apis/example.com/v1/namespaces/default/apiroutes?watch=true&resourceVersion=84213

200 OK
Transfer-Encoding: chunked

{"type":"ADDED",   "object":{"metadata":{"name":"asset-query","resourceVersion":"84219"},...}}
{"type":"MODIFIED","object":{"metadata":{"name":"asset-query","resourceVersion":"84501"},...}}
{"type":"DELETED", "object":{"metadata":{"name":"asset-query","resourceVersion":"84702"},...}}
```

응답이 끝나지 않는 HTTP 스트림이다. 커넥션을 열어두고 **서버가 밀어준다.** 변경이 없으면 네트워크에 아무것도 흐르지 않는다.

**3) 로컬 캐시에 반영**

받은 이벤트로 메모리 안의 Store 를 갱신한다. 그래서 reconcile 안에서 CR 을 조회해도 **apiserver 로 요청이 나가지 않는다.** 캐시에서 읽는다. Operator 가 수백 개 CR 을 다뤄도 apiserver 에 부담을 주지 않는 이유다.

**4) WorkQueue 에 키 적재**

이벤트가 곧바로 reconcile 을 호출하지 않는다. `namespace/name` 키만 큐에 넣는다. 같은 CR 에 이벤트가 연달아 오면 키는 하나로 합쳐진다.

```text
100ms 안에 MODIFIED 3개 도착 (같은 CR)
  → 큐에 키 1개
  → reconcile 1회 호출
```

reconcile 이 에러를 반환하면 지수 백오프로 재시도하고, `RequeueAfter` 를 반환하면 지정 시간 뒤에 다시 호출된다.

### 4.2 polling 과의 차이

| | polling (`@Scheduled`) | watch (Informer) |
|---|---|---|
| 주도권 | 클라이언트가 묻는다 | 서버가 밀어준다 |
| 변경 없을 때 | 매 주기 쿼리 발생 | 트래픽 없음 |
| 지연 | 최대 주기만큼 | 수십 ms |
| 커넥션 | 매번 새로 맺음 | 길게 유지 |
| 누락 | 주기 사이 변경을 놓칠 수 있음 | resourceVersion 으로 이어받음 |

1 절에서 본 xDS 컨트롤 플레인과 같은 모양이다. 내가 만든 xDS 서버가 BackOffice 호출을 받아 DB 를 갱신하고 Envoy 에 push 했던 것처럼, apiserver 가 Controller 에 push 한다. **Operator 는 xDS 구조에서 Envoy 자리가 아니라 Controller 자리**다. 변경을 받아서 실제 세계를 맞추는 쪽이다.

### 4.3 그런데 동기화 배치 같은 면도 있다

watch 만으로는 불안하다. 두 가지 안전장치가 있고, 둘 다 1 절에서 말한 level-triggered 성질을 지탱한다.

**resourceVersion 끊김 → relist**

```text
410 Gone
{"kind":"Status","code":410,"reason":"Expired",
 "message":"too old resource version: 84213 (91002)"}
```

apiserver 의 watch cache 는 유한하다. Controller 가 오래 멈췄다 깨어나면 그 사이 이력이 캐시에서 밀려났을 수 있다. 그럼 Informer 는 **LIST 부터 다시 한다.** 사실상 동기화 배치 한 바퀴가 돈다.

**주기적 resync**

`controller-runtime` 의 `SyncPeriod` 기본값은 **10시간**(±10% 지터)이다. 이 주기가 되면 캐시에 있는 모든 객체를 다시 큐에 넣는다.

중요한 건 이게 **apiserver 를 다시 조회하는 게 아니라 로컬 캐시에서 재발행**한다는 점이다. 목적은 "CR 은 안 바뀌었는데 실제 리소스가 누군가에 의해 바뀐 경우"의 복구다. 누가 Deployment 를 손으로 지웠다면 CR 이벤트는 없지만 resync 가 돌면서 다시 만들어 준다.

그래서 reconcile 은 **반드시 멱등**이어야 한다. 바뀐 게 없어도 호출되고, 같은 객체에 대해 여러 번 호출된다. 2 절에서 "할 일 없음으로 끝나는 경우가 대부분"이라고 한 이유다.

### 4.4 watch 경로는 어디서 오는가

Informer 가 구독하는 경로는 CRD 정의에서 그대로 조립된다.

![쿠버네티스 API 경로가 CRD 정의에서 조립되는 과정을 보여주는 그림. 경로는 호스트 뒤에 고정 구간인 apis, group 인 example.com, version 인 v1, namespace 구간인 namespaces default, plural 인 apiroutes 로 나뉜다. apis 는 그룹 있는 리소스를 위한 고정 구간이고, example.com 은 CRD 의 spec.group 에서, v1 은 versions 배열의 name 에서, namespaces default 구간은 scope 가 Namespaced 일 때만 생기며, apiroutes 는 spec.names.plural 에서 온다. 아래 왼쪽 상자는 CRD 의 name 이 plural.group 형식으로 강제되고 plural 은 소문자만 가능하다고 설명한다. 아래 오른쪽 상자는 kind 가 경로에 나오지 않는다는 점을 강조하며, kind ApiRoute 는 YAML 의 타입 이름이고 plural apiroutes 는 URL 경로의 이름이며 apiserver 가 kind 를 plural 로 매핑해 라우팅한다고 적혀 있다.](/assets/img/posts/k8s-operator-xds/api-path-anatomy.svg){: .normal width="860" height="330" }

5.1 절에서 정의할 CR 과 대응시켜 보면 이렇다.

| 경로 구간 | 값 | 출처 |
|---|---|---|
| group | `example.com` | `spec.group` |
| version | `v1` | `spec.versions[].name` |
| plural | `apiroutes` | `spec.names.plural` |

CRD 의 `metadata.name` 이 `<plural>.<group>` 형식이어야 한다는 제약이 이 둘을 묶어 준다. 그래서 CRD 이름만 봐도 watch 경로를 알 수 있다.

**group 이 도메인 형태인 이유**는 이름 충돌 방지다. 패키지명을 `com.example.foo` 로 쓰는 것과 같다. `monitoring.coreos.com`(Prometheus Operator), `kafka.strimzi.io`(Strimzi), `networking.istio.io`(Istio) 처럼 각자 통제하는 도메인을 쓰는 것이 관례다. `k8s.io` 로 끝나는 그룹은 공식 예약 영역이라 쓰면 안 된다.

**`/apis` 와 `/api` 가 다른 것**도 알아두면 혼란이 줄어든다.

```text
/api/v1/namespaces/default/pods                      ← core 그룹 (그룹명 없음)
/apis/apps/v1/namespaces/default/deployments         ← 그룹 있음
/apis/example.com/v1/namespaces/default/apiroutes    ← 커스텀
```

Pod, Service, ConfigMap 같은 초기 리소스는 그룹 개념이 생기기 전에 만들어져서 그룹이 없다. 그래서 YAML 에도 `apiVersion: v1` 이라고 쓴다. 역사적 유산이다.

### 4.5 권한이 없으면 시작조차 못 한다

Controller 도 apiserver 입장에서는 그냥 클라이언트다. RBAC 가 없으면 `403 Forbidden` 을 받는다.

```yaml
rules:
  - apiGroups: ["example.com"]
    resources: ["apiroutes"]
    verbs: ["get", "list", "watch", "update", "patch"]
  - apiGroups: ["example.com"]
    resources: ["apiroutes/status"]   # status 서브리소스는 따로 지정해야 한다
    verbs: ["get", "update", "patch"]
```

`list` 와 `watch` 가 없으면 Informer 가 아예 시작되지 못한다. Operator 를 배포했는데 reconcile 이 한 번도 호출되지 않는다면 여기를 먼저 본다.

reconcile 결과를 CR 에 되돌려 쓸 때는 `status` 서브리소스를 쓴다. 3 절에서 본 spec/status 분리가 여기서 실제로 쓰인다.

```text
PATCH /apis/example.com/v1/namespaces/default/apiroutes/asset-query/status
Content-Type: application/merge-patch+json

{"status":{"conditions":[{"type":"Ready","status":"True","reason":"EnvoyConfigPushed"}]}}
```

### 4.6 직접 확인해 보기

개념보다 한 번 보는 게 빠르다.

```bash
# kubectl 이 실제로 날리는 요청을 그대로 보기
kubectl get apiroutes -w --v=8

# 인증만 kubectl 에 맡기고 경로를 직접 두드리기
kubectl get --raw /apis/example.com/v1 | python3 -m json.tool

# 등록된 리소스의 그룹 · 스코프 · kind 를 한눈에
kubectl api-resources --api-group=example.com
# NAME        SHORTNAMES   APIVERSION       NAMESPACED   KIND
# apiroutes   ar           example.com/v1   true         ApiRoute

# apiserver 를 localhost 로 프록시해 watch 스트림을 직접 받기
kubectl proxy --port=8001 &
curl -s 'http://localhost:8001/apis/example.com/v1/namespaces/default/apiroutes?watch=true'
```

마지막 명령을 띄워 두고 다른 터미널에서 CR 을 수정하면 이벤트가 한 줄씩 흘러나온다. **Controller 가 보는 것과 완전히 같은 스트림**이다.

## 5. Envoy 라우팅을 CRD 로 다뤄 본다

개념만으로는 잘 안 붙으니 실제로 만들어 보자. 목표는 이렇다. **Envoy 의 라우팅과 RateLimit 정책을 CR 로 선언하면, 컨트롤러가 그걸 xDS 로 변환해 Envoy 에 push 한다.**

Java 에는 fabric8 Kubernetes Client 기반의 **Java Operator SDK** 가 있다.

```xml
<dependency>
  <groupId>io.javaoperatorsdk</groupId>
  <artifactId>operator-framework</artifactId>
</dependency>
```

### 5.1 CR 을 자바 클래스로 정의한다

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

Controller 코드에 검증을 넣는 것보다 깔끔하다. **플랫폼의 정책을 API 레벨에서 강제하는 것**이고, 잘못된 선언이 애초에 저장되지 않는다.

### 5.2 사용자가 쓰는 것은 이게 전부다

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

listener, filter chain, cluster 같은 Envoy 용어가 한 번도 나오지 않는다. **사용자는 Envoy 를 몰라도 되고, 게이트웨이 담당자에게 요청할 필요도 없다.** 이 지점이 뒤에서 "매니지드 서비스"라고 부르는 것의 실체다.

### 5.3 Reconciler 를 구현한다

```java
@ControllerConfiguration
@RequiredArgsConstructor
public class ApiRouteReconciler implements Reconciler<ApiRoute> {

    private final KubernetesClient client;
    private final XdsSnapshotCache snapshotCache;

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

        // 2) Envoy 리소스로 변환한다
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

![ApiRoute CR 하나가 Envoy 설정이 되기까지의 전체 경로를 보여주는 구조도. 왼쪽 위에서 사용자가 kind ApiRoute 와 path 와 backend 만 선언하며 Envoy 를 몰라도 된다. 이것이 K8s API Server 로 apply 되어 스키마 검증을 거쳐 etcd 에 저장되고 RBAC 과 변경 이력이 붙으며, 정책 저장소 역할을 API 서버가 대신한다. 오른쪽의 Controller 는 xDS 컨트롤 플레인 역할을 하며 watch 로 변경을 받아 다섯 단계를 수행한다. ApiRoute 를 하나가 아니라 전체 목록으로 읽고, Envoy 리소스인 Route 와 Cluster 와 Listener 로 변환하고, 버전을 내용의 SHA 해시로 만들고, 스냅샷을 통째로 교체하며 부분 수정하지 않고, status 에 accepted 와 pushedAt 을 기록한다. 전체 재구성이므로 자동으로 멱등이며 삭제 처리도 공짜로 된다. 왼쪽 가운데에는 corev1.Endpoints 가 있는데 백엔드 Pod 가 뜨고 죽는 것은 CR 과 무관하게 일어나므로 이것도 watch 대상이며 EDS 를 갱신한다. Controller 는 xDS gRPC 스트림으로 아래쪽 Envoy 데이터 플레인에 전달하고, Envoy 는 LDS 리스너와 RDS 라우트와 CDS 클러스터와 EDS 엔드포인트를 받아 자기 설정을 교체하며 설정 파일 재배포도 프로세스 재시작도 없다. 왼쪽 아래에서 클라이언트 트래픽이 들어와 RateLimit 과 timeout 이 적용된 뒤 백엔드로 프록시된다. 맨 아래에는 컨트롤 플레인을 직접 만들 때와 달라지는 지점은 저장소와 트리거 두 칸뿐이며 변환과 push 로직은 그대로 쓸 수 있다는 결론이 있다.](/assets/img/posts/k8s-operator-xds/apiroute-xds.svg){: .normal width="860" height="440" }

### 5.4 이 예제에서 배울 설계 포인트

**변경분 적용이 아니라 전체 재구성.** CR 하나가 바뀌었다고 그 route 만 고치려 하면 상태 추적이 복잡해진다. 매번 전체 목록을 읽어 스냅샷을 통째로 다시 만들고 교체하면 자동으로 멱등해진다. xDS 가 애초에 state-of-the-world 방식이라 궁합도 맞는다.

**버전은 내용 해시로.** 타임스탬프나 카운터로 두면 내용이 안 바뀌어도 Envoy 가 설정을 다시 받는다. 내용 해시로 두면 변화가 없을 때 push 가 일어나지 않는다. 멱등성을 버전 전략으로 구현하는 셈이다.

**CR 외의 것도 watch 해야 한다.** 백엔드 Pod 가 뜨고 죽는 건 ApiRoute CR 과 무관하게 일어난다. 그래도 EDS 를 갱신해야 하므로 Endpoints 도 watch 대상이다. 원하는 상태의 입력이 여러 소스에서 온다는 게 실제 Operator 의 현실이다.

**삭제 처리.** CR 이 삭제되면 route 도 사라져야 하는데, 전체 재구성 방식에서는 자동으로 해결된다. 삭제된 CR 은 목록에 안 나오니까. 반대로 외부 시스템에 흔적을 남기는 Operator 라면 finalizer 가 필요해진다.

**무엇을 노출하고 무엇을 감출지.** `timeoutSeconds` 는 노출했고 filter chain 은 감췄다. `maximum: 30` 으로 상한도 걸었다. 이 선이 곧 플랫폼이 책임지는 범위다.

## 6. 실제 사례 ① istiod

같은 구조의 가장 유명한 구현체가 Istio 다. 사용자는 `VirtualService` 같은 CRD 를 선언하고, 컨트롤 플레인인 istiod 가 그걸 Envoy 설정으로 번역해 사이드카에 내려보낸다. 앞의 ApiRoute 예제와 골격이 같다.

![istiod 의 내부 구성과 설정 전달 경로를 보여주는 구조도. 왼쪽 입력에는 사용자가 선언하는 Istio CRD 로 VirtualService, DestinationRule, Gateway, ServiceEntry, AuthorizationPolicy 가 있고, 그 아래 K8s 기본 리소스로 Service 와 Endpoints 가 있으며 Pod 가 뜨고 죽는 것도 입력이 된다. 이들을 watch 하는 가운데 istiod 는 예전의 Pilot 과 Citadel 과 Galley 가 한 바이너리로 합쳐진 것으로, 내부에 세 단계가 있다. 첫째 Config Controller 가 watch 이벤트를 받아 내부 모델로 변환하고, 둘째 기본 100밀리초의 debounce 로 롤아웃 중 이벤트 폭주를 한 번의 push 로 묶으며, 셋째 PushContext 를 구성하고 xDS 를 생성하는데 match 규칙 평가와 트래픽 정책 적용과 권한 규칙 반영을 거쳐 프록시별로 필요한 리소스만 만들어내는 가장 CPU 를 많이 쓰는 단계이고 이것이 앞 예제의 toSnapshot 메서드에 해당한다. 오른쪽에는 무엇이 무엇으로 바뀌는지 표가 있는데 Gateway 는 LDS 리스너로, VirtualService 는 RDS 라우트로, DestinationRule 은 CDS 클러스터로, Endpoints 는 EDS 엔드포인트로, 인증서 회전은 SDS 시크릿으로 변환되며 사용자는 Istio 용어로 쓰고 Envoy 용어는 istiod 가 만든다. istiod 는 ADS gRPC 스트림으로 아래쪽 Envoy 사이드카에 전달하며 프록시마다 스트림을 하나씩 유지하고, kubectl apply 부터 Envoy 반영까지 보통 1초에서 5초가 걸린다. 왼쪽 아래 붉은 상자는 용어 주의로, istiod 는 보통 Operator 라 부르지 않고 컨트롤 플레인이라 부르지만 CRD 를 watch 해 현실을 수렴시키는 동작은 정확히 같은 패턴이며, IstioOperator CRD 는 별개로 Istio 자체의 설치와 수명주기용이고 지금은 helm 이나 istioctl 로 대체됐다고 적혀 있다.](/assets/img/posts/k8s-operator-xds/istiod.svg){: .normal width="860" height="460" }

흐름을 글로 쓰면 이렇다. `kubectl apply` 로 VirtualService 를 저장하면 API 서버가 etcd 에 쓰고, istiod 의 Config Controller 가 watch 이벤트를 받아 내부 모델로 변환한 뒤 xDS 서버에 알린다. xDS 서버는 곧바로 보내지 않고 잠깐 기다렸다가(debounce) 변경들을 묶어서 처리한다. 그 다음 영향받는 프록시를 추려 각각에 필요한 설정을 만들어 gRPC 스트림으로 내려보낸다. 적용까지 보통 몇 초다.

눈여겨볼 지점이 몇 개 있다.

**debounce 는 이벤트 기반이 되면서 필요해진 장치다.** 호출 시점에 전파하는 방식이나 주기적 폴링 방식에서는 변경이 자연스럽게 묶인다. watch 로 바꾸면 이벤트가 오는 족족 반응하게 되는데, 롤아웃 중에는 Endpoints 변경이 쏟아진다. 그래서 짧은 시간 동안 모아서 한 번에 처리한다. **level-triggered 로 가면 반드시 만나는 문제**다.

**추상 수준이 한 겹 더 있다.** 사용자는 Istio 용어로 쓰고 Envoy 용어는 istiod 가 만든다. ApiRoute 예제에서 `path` 와 `backend` 만 노출하고 cluster 이름을 내부에서 조합했던 것과 같은 설계다.

**용어는 구분해 두는 게 좋다.** istiod 를 보통 Operator 라고 부르지는 않는다. 컨트롤 플레인이라고 부른다. 다만 CRD 를 watch 해서 현실을 수렴시키는 동작은 정확히 같은 패턴이다. 한편 `IstioOperator` 라는 CRD 가 따로 있었는데 그건 Istio 자체의 설치와 수명주기 관리용이고, 지금은 helm 이나 istioctl 쪽으로 정리됐다. 이름이 겹쳐서 헷갈리기 쉬운 부분이다.

## 7. 실제 사례 ② Strimzi

Kafka 를 K8s 위에서 운영하는 Operator 다. istiod 와 같은 패턴이면서, **현실을 바꾸는 손이 다르다**는 점에서 좋은 대조가 된다.

사용자는 `Kafka` 리소스 하나와 `KafkaNodePool` 리소스를 선언하면 된다. 브로커용과 KRaft 컨트롤러용으로 노드 풀을 나누는 구성이 기본이다. 노드 풀은 `strimzi.io/cluster` 레이블로 어느 Kafka 클러스터에 속하는지 가리키고, 설정을 지정하지 않으면 Kafka 리소스에서 상속받되 양쪽에 다 있으면 노드 풀 쪽이 우선한다. **상속과 오버라이드 규칙까지 API 설계에 들어가 있다.**

![Strimzi 의 구성과 동작을 보여주는 구조도. 왼쪽에 사용자가 쓰는 CR 세 가지가 있다. 첫째 Kafka 와 KafkaNodePool 은 version 과 listeners 와 storage 와 replicas 와 roles 를 담으며 클러스터 공통 설정은 Kafka 에 노드별 설정은 NodePool 이 우선한다. 둘째 KafkaTopic 은 partitions 와 replicas 를 담으며 토픽을 Git 으로 관리하게 된다. 셋째 KafkaUser 는 authentication 과 ACL 을 담으며 CR 하나로 사용자와 권한과 인증정보가 함께 처리된다. 가운데에는 두 Operator 가 있다. Cluster Operator 는 클러스터 생성과 확장과 업그레이드, 인증서 발급과 자동 갱신을 맡으며 reconcile 로 계속 상태를 맞춘다. Entity Operator 는 Topic Operator 와 User Operator 로 구성되어 Kafka Admin API 를 호출하므로 kafka-topics 스크립트에 접속할 일이 없어진다. 오른쪽 위에는 Operator 가 만들어내는 K8s 리소스로 StrimziPodSet 이 Pod 를 만들고 이는 StatefulSet 대신 자체 리소스를 만들어 쓴 것이며, PVC 는 storage 선언을 해석해 Pod 마다 생성되고, Service 는 bootstrap 과 Headless 인 brokers 가 있고, Secret 은 cluster-ca 와 clients-ca 와 브로커 인증서이며, ConfigMap 은 server.properties 와 메트릭 설정이다. node.id 와 쿼럼 투표자 목록도 자동 계산되며 사용자는 이 중 어느 것도 직접 쓰지 않았고 StrimziPodSet 은 내부용이라 손대면 안 된다. 오른쪽 아래에는 실제 Kafka 클러스터 내부 상태로 토픽과 파티션과 ACL 과 사용자가 있으며 K8s 가 모르는 영역이라 Admin API 로 직접 맞춘다. 하단 왼쪽에는 코드로 옮겨진 운영 지식이 정리되어 있는데, 업그레이드는 컨트롤러에서 브로커 순으로 한 번에 한 대씩 하며 ISR 회복을 기다리고 프로토콜 버전을 단계적으로 전환하고, 인증서는 만기 전에 갱신하고 해당 Pod 만 순차 재시작하며 아무도 요청하지 않았는데 하는 이유는 루프가 계속 돌기 때문이고, 컨트롤러 역할 노드 풀은 쿼럼 제약으로 스케일링이 불가능하며 잘못된 선언을 API 레벨에서 막는 것도 역할이다. 하단 오른쪽 붉은 상자에는 자동화하지 않은 것도 설계 판단이라는 내용이 있는데, 브로커를 3에서 5로 늘리면 Pod 와 PVC 와 인증서는 늘어나지만 기존 파티션은 그대로 남아 데이터가 따라가지 않으므로 재분배는 KafkaRebalance CR 로 따로 선언하게 해두었으며, 증설과 재분배를 별개 관심사로 분리한 것은 무엇을 자동화하고 무엇은 사용자가 의도적으로 결정하게 둘지의 선택이라고 적혀 있다.](/assets/img/posts/k8s-operator-xds/strimzi.svg){: .normal width="860" height="470" }

여기서 눈여겨볼 게 세 가지다.

**사용자용 API 와 내부 리소스가 분리되어 있다.** `KafkaNodePool` 은 사용자가 직접 만들고 관리하는 리소스지만, `StrimziPodSet` 은 Strimzi 가 내부적으로만 쓰며 손대면 안 되는 리소스다. 잘 설계된 Operator 의 특징이다. 참고로 StrimziPodSet 은 StatefulSet 이 하던 Pod 관리를 대체하려고 만든 것이다. **StatefulSet 의 롤링 방식이 Kafka 에 맞지 않아 자기만의 Pod 관리 리소스를 만들어 버린 것**인데, 운영 지식이 코드가 된 가장 극명한 예다.

**진짜 가치는 변경할 때 나온다.** 클러스터를 처음 띄우는 건 Helm 으로도 된다. Operator 의 값은 그 이후다. `version` 만 올리면 컨트롤러와 브로커를 순서대로, 한 번에 한 대씩, ISR 이 회복될 때까지 기다리며 롤링한다. 중간에 프로토콜 버전과 메타데이터 버전 전환까지 단계적으로 처리한다. Kafka 업그레이드를 손으로 해본 적이 있다면 이 한 줄이 얼마나 많은 걸 숨기는지 알 것이다. 인증서도 아무도 요청하지 않았는데 만기 전에 갱신하고 필요한 Pod 만 순차 재시작한다. **루프가 계속 도는 level-triggered 라서 가능한 일**이다.

**자동화하지 않은 것도 판단이다.** 브로커를 3개에서 5개로 늘리면 Pod 와 PVC 와 인증서는 늘어나지만 기존 파티션은 그대로 남는다. 데이터는 따라가지 않는다. 그래서 재분배는 `KafkaRebalance` CR 로 따로 선언하게 되어 있다. 증설과 재분배를 별개 관심사로 분리한 것이다. 한편 컨트롤러 역할을 포함한 노드 풀은 스케일링 자체가 막혀 있다. Raft 쿼럼 특성 때문인데, **잘못된 선언을 API 레벨에서 거부하는 것도 Operator 의 역할**이다.

## 8. 두 사례를 나란히 놓으면

같은 패턴인데 "현실을 바꾸는 손"이 다르다. 이 축으로 보면 Operator 의 범위가 분명해진다.

| | istiod | Strimzi |
|---|---|---|
| 입력 | Istio CRD + Service/Endpoints | Kafka · KafkaNodePool · KafkaTopic · KafkaUser |
| 변환 결과 | xDS 리소스 (LDS/RDS/CDS/EDS/SDS) | K8s 리소스 + Kafka 내부 상태 |
| 반영 수단 | gRPC 스트림으로 프록시에 push | 리소스를 만들고 Admin API 를 호출 |
| 상태를 가진 쪽 | Envoy 프로세스의 메모리 | PVC 에 담긴 데이터, 토픽, ACL |
| 어려운 지점 | 변경 폭주 제어, 프록시별 설정 범위 | 순서 있는 롤링, 쿼럼, 데이터 이동 |
| 공통점 | **선언된 상태를 런타임에 지속 수렴시킨다** | 같음 |

Envoy 를 쓰는 쪽이 익숙하다면 왼쪽 열부터 보면 된다. 저장소를 CRD 로 두고 트리거를 watch 로 두면 그대로 istiod 의 축소판이 된다.

## 9. 언제 쓰고, 언제 쓰지 않는가

여기까지 읽으면 Operator 가 좋은 도구로 보인다. 그런데 도입 판단은 반대 방향에서 해야 한다. **CRD 를 하나 만들면 클러스터의 API 표면이 늘고, 사용자 매니페스트가 거기 묶이고, 필드 이름 하나 바꾸기가 어려워진다.** 그 비용을 지불할 이유가 있어야 한다.

### 9.1 Helm 과의 차이를 먼저 세운다

"사용자가 YAML 열 줄만 쓰면 되게 한다"는 Helm 으로도 된다. 그래서 편의성은 판단 기준이 못 된다.

| | Helm | Operator |
|---|---|---|
| 하는 일 | 템플릿을 **한 번** 펼친다 | 선언을 받아 **계속** 맞춘다 |
| 설치 후 | 관여하지 않는다 | 지켜보고 있다 |
| 누가 Deployment 를 지우면 | 모른다 | 되돌린다 |
| 순서 있는 업그레이드 | 사람이 절차를 안다 | 코드가 절차를 안다 |
| 비유 | 설치 스크립트 | 상주하는 운영자 |

이름이 그대로 말해 준다. **Operator = 운영자.** 사람이 하던 운영을 코드로 옮긴 것이다. 그래서 판단의 질문도 "편한가"가 아니라 **"사람이 손으로 하는 일이 남아 있는가"** 가 된다.

### 9.2 두 개의 트리거

reconcile 이 호출되는 사건은 두 가지다. 하나만 생각하면 판단이 반쪽이 된다.

![Operator 도입 판단을 보여주는 흐름도. 트리거가 두 개인데 첫째는 선언이 바뀜으로 사용자가 CR 을 수정하는 경우이며 라우팅 규칙 변경이나 replicas 조정이나 신규 서비스 온보딩이 예시이고 CR 의 watch 이벤트로 수십 밀리초 안에 알아챈다. 둘째는 현실이 어긋남으로 사용자는 아무것도 바꾸지 않았는데 파드가 죽거나 인증서 만료가 임박하거나 누가 ConfigMap 을 손으로 수정한 경우이며 자식 리소스 watch 와 주기적 resync 로 알아챈다. 두 트리거가 합쳐져 하나의 질문으로 모인다. 그때 사람이 손으로 해야 하는 일이 있는가, 즉 절차를 기억하고 순서대로 수행해야 하는 일이 있는가. 없으면 Operator 가 필요하지 않고 Helm 이나 Kustomize 나 ConfigMap 으로 충분하며 값을 그대로 넣는 수준이면 CRD 는 추상만 늘린다. 있으면 Operator 가 값을 하지만 단 한 번 돌면 끝이 아니라 계속 돌아야 할 때이며 특정 시점의 작업이면 Cron 이나 Airflow 로 충분하다.](/assets/img/posts/k8s-operator-xds/when-to-use.svg){: .normal width="860" height="470" }

**① 선언이 바뀔 때** — 사용자가 CR 을 고친다. 이쪽은 직관적이다. Helm 으로도 사람이 `helm upgrade` 를 치면 되는 영역이기도 하다.

**② 현실이 어긋날 때** — 이쪽이 Helm 으로 안 되는 부분이고, 대개 간과된다. 사용자는 아무것도 바꾸지 않았는데 할 일이 생긴다.

- 파드가 죽었다
- 인증서 만료가 다가온다
- 누가 ConfigMap 을 손으로 고쳤다
- 외부 시스템의 설정이 CR 과 어긋났다

1 절에서 본 level-triggered 가 ②를 위한 성질이고, 4.3 절의 relist 와 resync 가 그걸 실제로 구현하는 장치다.

### 9.3 가장 공감되는 사례 — 인증서

Operator 의 가치가 "YAML 이 짧아진다"가 아니라는 걸 가장 분명하게 보여주는 예다.

인증서가 90일마다 만료된다. Operator 가 없으면 이렇게 돌아간다.

1. 캘린더에 알림을 걸어 둔다
2. 담당자가 갱신 절차 문서를 연다
3. 발급받고, Secret 을 교체하고, 파드를 재시작한다
4. 서비스가 30개면 30번 한다
5. 담당자가 휴가면 다른 사람이 문서를 읽는다
6. 담당자가 퇴사하면 문서가 낡아 있다
7. 한 번 까먹으면 **전사 장애**다

cert-manager 를 깔면 `Certificate` CR 하나로 발급·갱신·Secret 교체가 전부 자동이 된다. **90일마다 아무 일도 일어나지 않는다.**

Strimzi 도 같다. 브로커가 새벽 3시에 죽으면 Operator 없이는 사람이 일어나서 ISR 복구를 지켜보고 재배치를 돌린다. Strimzi 가 있으면 **알림이 오지 않는다.** 아침에 로그를 보면 3분 만에 복구됐다고 적혀 있다.

두 사례의 공통점은 편의가 아니다.

> **사람이 반복해서 하던 일, 그 사람이 없으면 못 하던 일이 없어졌다.**

Operator 는 **버스 팩터를 없애는 도구**다.

### 9.4 그래서 판단 기준

> **선언이 바뀌거나 현실이 어긋났을 때, 사람이 손으로 해야 하는 일이 있는가.**
>
> 있으면 Operator. 둘 다 없으면 Helm.

여기에 조건이 하나 더 붙는다. **그 일이 특정 시점의 작업인가, 상태 유지인가.**

| 자동화의 성격 | 적합한 도구 |
|---|---|
| 배포할 때 한 번 | Jenkins · GitHub Actions |
| 매일 새벽 3시에 한 번 | Cron · Airflow |
| **상태가 어긋날 때마다** | Operator |

Jenkins 로 "인증서 만료 7일 전 갱신" 잡을 만들 수도 있고 실제로 많이 그렇게 한다. 그런데 그 잡은 **정해진 시간에만 돌고 지금 상태를 모른다.** 어제 누가 Secret 을 지웠으면 다음 주기까지 깨진 채로 있다. 그 사이를 메꾸는 것이 Operator 다.

### 9.5 안 쓰는 게 맞는 경우

| 필요한 것 | 답 |
|---|---|
| YAML 중복 제거 | Helm · Kustomize |
| 환경별 값 분기 | Helm values |
| 설정을 런타임에 바꾸기 | ConfigMap + 리로드 |
| 한 번 배포하고 끝 | Helm |
| 정해진 시각의 작업 | Cron · Airflow |

그리고 **설정이 자주 바뀌더라도 반영이 단순 치환이면** ConfigMap 으로 충분하다. 바뀐 뒤에 "순서가 있는 할 일"이 있어야 Operator 가 값을 한다. 값을 복사해 넣는 것과, 값을 보고 파티션을 재배치하는 것의 차이다.

### 9.6 내가 만든 xDS 컨트롤 플레인에 적용해 보면

솔직하게 보면, 직접 만든 xDS 서버에 Operator 를 씌워서 새로 자동화되는 것이 많지 않다. **이미 Operator 가 하는 일의 일부를 하고 있기 때문**이다. 설정을 받아 런타임에 반영하는 부분은 이미 자동화되어 있다.

그래서 선택지를 셋으로 본다.

| | 내용 | 내 xDS 서버 |
|---|---|---|
| **A. 지금 구조** | 백오피스 입력 → xDS push | 유지 |
| **B. CRD · Controller 추가** | 설정 입력을 CR 로 옮기고 Controller 가 xDS 서버를 호출 | **유지** |
| **C. Istio 로 교체** | istiod 가 컨트롤 플레인을 대체 | 버린다 |

B 가 자주 빠지는 선택지다. 투자를 보존하면서 선언형과 드리프트 복구를 얻는다. 설정이 DB 가 아니라 Git 에 남고, `kubectl get` 과 RBAC 가 그대로 붙는다.

C 는 확장이 아니라 교체다. 둘 다 Envoy 에 xDS 를 내려보내는 주체라서 공존하지 않는다. 그리고 Istio 는 라우팅만 필요한 경우에는 범위가 과하다. mTLS, 트레이싱, 트래픽 정책이 **같이 필요해질 때** 맞는 선택이다.

다만 현실적인 이유가 하나 더 있다. 직접 만든 컨트롤 플레인은 **만든 사람이 떠나면 아무도 모른다.** 조직이 커지는 상황에서 "남이 만든 것으로 교체"는 기술적 열등이 아니라 운영 판단이 된다. 9.3 절의 버스 팩터 이야기가 여기에도 적용된다.

## 10. "Operator 기반 Managed Service" 란

Operator 를 이야기할 때 같이 나오는 말이 매니지드 서비스다. 두 단어가 붙어 다니는데, 가리키는 층이 다르다.

AWS 에서 RDS 를 쓸 때 사용자는 "MySQL 8.0, 레플리카 2대"를 고르면 끝이다. 백업과 패치와 페일오버는 플랫폼이 책임진다. 사용자는 DB 전문가가 될 필요가 없다. 이걸 폐쇄망이나 사내 클러스터 안에 직접 만드는 일이 Operator 기반 매니지드 서비스다. 현업 개발팀이 DB 든 Kafka 든 게이트웨이 라우팅이든 **티켓을 끊지 않고 셀프서비스로 받아 쓰게** 만드는 것이고, 그 구현 수단이 Operator 다.

| | 기술 패턴 | 서비스 제공 모델 |
|---|---|---|
| 무엇 | CRD + reconcile | 플랫폼 엔지니어링 |
| 관심사 | 멱등성, watch, 수렴 | 어떤 워크로드를 상품화할지, 어디까지 자동화할지 |
| 핵심 질문 | reconcile 을 어떻게 구현하나 | 사용자가 무엇을 직접 하지 않게 만들 것인가 |

설계의 핵심 판단은 늘 같은 질문으로 돌아온다.

> **무엇을 자동화하고, 무엇은 사용자가 의도적으로 선언하게 둘 것인가.**

Strimzi 가 증설은 자동화하고 파티션 재분배는 분리한 것, ApiRoute 예제에서 timeout 은 열고 상한은 건 것, istiod 가 Envoy 용어를 감춘 것이 전부 같은 질문에 대한 답이다.

## 11. 정리

- **Operator = CRD + Controller.** K8s 밖의 도구가 아니라 컨트롤 플레인의 연장이다.
- 도입 판단은 **"사람이 손으로 하는 일이 남아 있는가"** 로 한다. 선언이 바뀔 때와 현실이 어긋날 때 둘 다 본다. 없으면 Helm 으로 충분하고, CRD 는 추상만 늘린다.
- **CRD** 는 API 서버에 타입과 스키마를 등록하는 것, **CR** 은 그 타입의 인스턴스, **Controller** 는 CR 을 보고 현실을 맞추는 쪽이다. CRD 만으로는 아무 일도 일어나지 않는다.
- **reconcile** 은 장부와 현실을 대조해 현실을 맞추는 일이다. 루프로 계속 돌기 때문에 멱등성이 전제다.
- Controller 는 **etcd 를 polling 하지 않는다.** apiserver 에 list 한 번, 그 뒤로는 watch 스트림을 받는다. etcd 와 말하는 것은 apiserver 하나뿐이고, `kubectl` 도 같은 API 를 쓰는 또 하나의 클라이언트다.
- watch 가 구독하는 경로(`/apis/{group}/{version}/{plural}`)는 **CRD 정의에서 그대로 조립된다.** 그래서 CRD 이름만 봐도 경로를 알 수 있다.
- 그럼에도 **relist(410)** 와 **주기적 resync(기본 10시간)** 라는 동기화 배치 성격의 안전장치가 있다. 멱등성이 필요한 또 하나의 이유다.
- 호출 시점에 전파하는 컨트롤 플레인은 **edge-triggered**, Operator 는 **level-triggered** 다. 둘 다 재배포 없이 런타임에 반영한다는 모델은 같지만, 놓친 순간을 스스로 복구하는가에서 갈린다.
- **istiod 와 Strimzi** 는 같은 패턴의 두 얼굴이다. 한쪽은 프록시에 push 하고, 다른 한쪽은 리소스를 만들고 Admin API 를 호출한다.
- "Operator 기반 매니지드 서비스"는 결국 **운영 지식을 사람이 아니라 플랫폼에 넣고, 사용자에게는 단순한 인터페이스만 남기는 일**이다.

감을 잡고 싶다면 kubebuilder 든 Java Operator SDK 든 CRD 하나 만들어서 reconcile 에 로그만 찍어 보면 된다. CR 을 한 번 apply 했는데 reconcile 이 두세 번 호출되는 걸 보고 나면 "그래서 멱등해야 하는구나"가 머리가 아니라 손으로 이해된다.
