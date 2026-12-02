---
title: "Java Agent 에서 Grafana 까지 - OTLP · Collector · Prometheus 메트릭 파이프라인 구성"
date: 2026-12-02 10:30:00 +0900
categories: [Backend, Observability]
tags: [opentelemetry, otlp, prometheus, grafana, java, kubernetes, monitoring]
description: 코드 수정 없이 OTel Java Agent 로 메트릭을 뽑아 Collector 를 거쳐 Prometheus 에 적재하고 Grafana 로 보기까지. docker-compose 로 전 구간을 띄워 본다.
permalink: /posts/java-otel-collector-prometheus-grafana/
image:
  path: /assets/img/posts/otel-metrics/pipeline.svg
  alt: Java Agent 에서 Grafana 까지의 메트릭 수집 경로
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

운영 중인 Java 서비스에 메트릭을 붙여야 할 때, 보통 Micrometer 의존성을 추가하고 `@Timed` 를 붙이고 액추에이터를 열는 순서로 간다. 코드를 건드려야 하고, 서비스마다 반복해야 하고, 레거시 애플리케이션에는 적용하기 어렵다.

OpenTelemetry Java Agent 는 **코드를 한 줄도 고치지 않고** 이 일을 한다. JVM 기동 시 `-javaagent` 로 붙여 바이트코드를 계측하고, JVM 지표와 HTTP·JDBC 호출 지표를 OTLP 로 내보낸다.

이 글은 그 메트릭이 Grafana 차트로 보이기까지의 전 구간을 구성하는 과정이다. docker-compose 로 네 개 컨테이너를 띄워 눈으로 확인할 수 있게 했다.

## 목차

1. [전체 구조](#전체-구조)
2. [왜 Collector 를 거치는가](#왜-collector-를-거치는가)
3. [Prometheus 로 보내는 세 가지 경로](#prometheus-로-보내는-세-가지-경로)
4. [1단계 - Java Agent 붙이기](#1단계---java-agent-붙이기)
5. [2단계 - Collector 설정](#2단계---collector-설정)
6. [3단계 - Prometheus 설정](#3단계---prometheus-설정)
7. [4단계 - Grafana 설정](#4단계---grafana-설정)
8. [전체 docker-compose](#전체-docker-compose)
9. [메트릭 이름 변환 함정](#메트릭-이름-변환-함정)
10. [Kubernetes 에 올릴 때](#kubernetes-에-올릴-때)
11. [문제가 생겼을 때](#문제가-생겼을-때)
12. [정리](#정리)

## 전체 구조

![Java Agent 에서 Grafana 까지의 메트릭 수집 경로를 보여주는 구조도. 왼쪽부터 OTel Java Agent 가 붙은 Java 애플리케이션이 바이트코드를 계측해 JVM HTTP JDBC 지표를 만들고, OTLP gRPC 4317 포트로 푸시한다. OTel Collector 는 receivers 와 processors 와 exporters 로 구성되어 수집 가공 중계를 분리하며 앱 재배포 없이 라우팅을 바꿀 수 있다. Prometheus 가 Collector 의 8889 포트 metrics 엔드포인트를 스크랩해 TSDB 에 저장하고 PromQL 로 질의하며, Grafana 가 PromQL 로 대시보드와 알림을 만든다. Collector 를 기준으로 왼쪽은 앱이 보내는 push 구간, 오른쪽은 Prometheus 가 가져가는 pull 구간이다.](/assets/img/posts/otel-metrics/pipeline.svg){: .normal width="880" height="330" }

1. **Java Agent** — JVM 기동 시 붙어 바이트코드를 계측한다. 애플리케이션 코드 변경이 없다.
2. **OTLP push** — Agent 가 주기적으로(기본 60초) Collector 에 메트릭을 밀어 넣는다. gRPC 4317 또는 HTTP 4318.
3. **Collector** — 받고(receivers), 가공하고(processors), 내보낸다(exporters). 이 세 단계가 YAML 로 선언된다.
4. **scrape pull** — Prometheus 가 Collector 의 `/metrics` 를 긁어간다. 여기서 push 가 pull 로 바뀐다.
5. **Prometheus** — TSDB 에 적재하고 PromQL 질의를 제공한다.
6. **Grafana** — Prometheus 를 데이터소스로 삼아 대시보드를 그린다.

4번이 설계상 가장 중요한 선택이다. 뒤에서 세 가지 대안을 비교한다.

## 왜 Collector 를 거치는가

Agent 가 Prometheus 로 직접 보낼 수도 있다. 그런데도 Collector 를 두는 이유는 다음과 같다.

| 이유 | 내용 |
| --- | --- |
| 라우팅 분리 | 백엔드를 바꿀 때 Collector YAML 만 고친다. 앱 재배포가 없다 |
| 가공 지점 확보 | 레이블 추가·제거, 민감정보 제거, 샘플링, 집계를 한 곳에서 한다 |
| 버퍼링·재시도 | 백엔드가 잠시 죽어도 Collector 가 큐에 담아 재시도한다 |
| scrape 대상 축소 | 파드가 100개여도 Prometheus 는 Collector 몇 대만 긁는다 |
| 신호 확장 | 나중에 트레이스·로그를 붙일 때 같은 파이프라인에 올린다 |

특히 네 번째가 Kubernetes 환경에서 실질적이다. 파드가 수시로 뜨고 지는데 Prometheus 가 각 파드를 직접 scrape 하면 서비스 디스커버리 설정과 타겟 수가 함께 늘어난다.

## Prometheus 로 보내는 세 가지 경로

![Prometheus 까지 메트릭을 보내는 세 가지 경로를 비교한 그림. A 안은 Collector 의 prometheus exporter 를 Prometheus 가 스크랩하는 방식으로 pull 모델이 유지되어 up 메트릭과 staleness 가 정상 동작하며 권장된다. B 안은 Collector 의 otlphttp exporter 가 Prometheus 의 OTLP receiver 로 푸시하는 방식으로 OTLP 를 끝까지 유지하지만 up 메트릭이 없고 staleness 처리가 안 된다. C 안은 Collector 없이 Agent 의 prometheus exporter 를 9464 포트에서 직접 스크랩하는 방식으로 가장 단순하지만 파드마다 스크랩 대상이 늘고 가공 지점이 없으며 트레이스와 로그로 확장할 때 결국 Collector 가 필요해진다.](/assets/img/posts/otel-metrics/routing-options.svg){: .normal width="880" height="440" }

| | A. prometheus exporter + scrape | B. otlphttp + OTLP receiver | C. Agent 직접 scrape |
| --- | --- | --- | --- |
| 모델 | pull | push | pull |
| `up` 메트릭 | ✓ | ✗ | ✓ |
| staleness 처리 | ✓ | ✗ | ✓ |
| Collector 필요 | ✓ | ✓ | ✗ |
| scrape 대상 수 | Collector 수 | 없음 | 파드 수 |
| 권장도 | **권장** | 조건부 | PoC 용 |

B 안의 제약은 Prometheus 공식 문서가 분명히 밝히고 있다.

> The OTLP receiver allows Prometheus to accept OpenTelemetry metrics writes. Prometheus is best used as a Pull based system, and staleness, up metric, and other Pull enabled features won't work when you push OTLP metrics.

*— Prometheus Documentation, Feature flags*

`up` 메트릭이 없다는 건 **"이 서비스가 죽었다" 를 알 수 없다**는 뜻이다. 모니터링에서 이건 치명적이다. 그래서 이 글은 A 안으로 구성한다.

B 안이 필요한 경우도 있다. 네트워크 정책상 Prometheus 가 Collector 를 긁을 수 없고 반대 방향만 허용되는 환경이라면 선택지가 없다. 그때는 Prometheus 3.x 에서 이렇게 켠다.

```text
# Prometheus 3.0 부터 플래그가 바뀌었다
prometheus --web.enable-otlp-receiver

# 2.x 에서는 feature flag 였다 (3.x 에서도 동작하지만 deprecated)
prometheus --enable-feature=otlp-write-receiver
```

수신 엔드포인트는 `/api/v1/otlp/v1/metrics` 이고, Collector 쪽 exporter 는 이렇게 설정한다.

```yaml
exporters:
  otlphttp/prometheus:
    endpoint: http://prometheus:9090/api/v1/otlp
    tls:
      insecure: true
```

## 1단계 - Java Agent 붙이기

### 1) Agent 내려받기

```bash
curl -L -o opentelemetry-javaagent.jar \
  https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar
```

운영에서는 `latest` 를 쓰지 말고 버전을 고정해야 한다. Agent 는 바이트코드를 다루므로 버전이 바뀌면 계측 범위와 메트릭 이름이 달라질 수 있다.

### 2) 기동 옵션

시스템 프로퍼티와 환경변수 둘 다 쓸 수 있다. 환경변수가 컨테이너에서 다루기 편하다.

```bash
java -javaagent:/opt/otel/opentelemetry-javaagent.jar \
     -Dotel.service.name=order-api \
     -Dotel.resource.attributes=service.namespace=commerce,deployment.environment=prod,service.version=1.4.0 \
     -Dotel.metrics.exporter=otlp \
     -Dotel.traces.exporter=none \
     -Dotel.logs.exporter=none \
     -Dotel.exporter.otlp.protocol=grpc \
     -Dotel.exporter.otlp.endpoint=http://otel-collector:4317 \
     -Dotel.metric.export.interval=15000 \
     -jar app.jar
```

환경변수로 쓰면 이렇게 된다.

```bash
export OTEL_SERVICE_NAME=order-api
export OTEL_RESOURCE_ATTRIBUTES=service.namespace=commerce,deployment.environment=prod
export OTEL_METRICS_EXPORTER=otlp
export OTEL_TRACES_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
export OTEL_METRIC_EXPORT_INTERVAL=15000
```

### 3) 주요 옵션

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `otel.service.name` | `unknown_service:java` | **필수.** 안 주면 전부 같은 이름으로 섞인다 |
| `otel.metrics.exporter` | `otlp` | `otlp` · `prometheus` · `none` · 복수 지정 가능 |
| `otel.traces.exporter` | `otlp` | 메트릭만 쓸 거면 `none` 으로 꺼서 부하를 줄인다 |
| `otel.exporter.otlp.protocol` | `grpc` | `grpc` (4317) 또는 `http/protobuf` (4318) |
| `otel.exporter.otlp.endpoint` | `http://localhost:4317` | 프로토콜에 맞는 포트를 써야 한다 |
| `otel.metric.export.interval` | `60000` | 밀리초. 60초는 대시보드용으로 너무 길다 |
| `otel.resource.attributes` | 없음 | 모든 신호에 붙는 공통 레이블 |

**엔드포인트 경로 함정이 하나 있다.** `http/protobuf` 를 쓸 때 `OTEL_EXPORTER_OTLP_ENDPOINT` 에는 **베이스 URL 만** 넣는다. Agent 가 `/v1/metrics` 를 알아서 붙인다. 반면 신호별 오버라이드인 `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` 는 **전체 경로**를 줘야 하고 Agent 가 아무것도 붙이지 않는다.

```text
# 올바름
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://otel-collector:4318/v1/metrics

# 틀림 — /v1/metrics/v1/metrics 로 요청이 간다
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318/v1/metrics
```

### 4) Dockerfile

```dockerfile
FROM eclipse-temurin:21-jre

ARG OTEL_AGENT_VERSION=2.12.0
ADD https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v${OTEL_AGENT_VERSION}/opentelemetry-javaagent.jar /opt/otel/opentelemetry-javaagent.jar

COPY build/libs/app.jar /app.jar

ENV JAVA_TOOL_OPTIONS="-javaagent:/opt/otel/opentelemetry-javaagent.jar"
ENTRYPOINT ["java","-jar","/app.jar"]
```

`JAVA_TOOL_OPTIONS` 로 주면 ENTRYPOINT 를 건드리지 않아도 된다. 기존 이미지에 Agent 만 얹을 때 유용하다.

### 5) 잘 붙었는지 확인

Agent 가 붙으면 기동 로그에 버전이 찍힌다.

```text
[otel.javaagent 2026-12-02 10:30:11:482 +0900] [main] INFO io.opentelemetry.javaagent.tooling.VersionLogger
  - opentelemetry-javaagent - version: 2.12.0
```

메트릭이 실제로 나가는지 보려면 콘솔 exporter 를 임시로 추가한다.

```text
-Dotel.metrics.exporter=otlp,logging
```

## 2단계 - Collector 설정

`otel-collector-config.yaml` 이다. receivers · processors · exporters 를 선언하고, `service.pipelines` 에서 조립한다.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  # 네트워크 호출 횟수를 줄인다. 운영에서는 필수
  batch:
    timeout: 10s
    send_batch_size: 8192

  # 메모리 보호. 과부하 시 수신을 거부해 Collector 자체가 죽는 것을 막는다
  memory_limiter:
    check_interval: 1s
    limit_percentage: 75
    spike_limit_percentage: 15

  # 공통 레이블 주입
  resource:
    attributes:
      - key: collector.instance
        value: otel-collector-1
        action: insert

exporters:
  prometheus:
    endpoint: 0.0.0.0:8889
    # service.name 등 리소스 속성을 메트릭 레이블로 승격
    resource_to_telemetry_conversion:
      enabled: true
    # OTel 단위를 Prometheus 접미사로 변환 (_bytes, _seconds)
    add_metric_suffixes: true

  # 디버깅용. 운영에서는 제거하거나 verbosity 를 낮춘다
  debug:
    verbosity: basic

service:
  # Collector 자신의 상태 메트릭
  telemetry:
    metrics:
      level: basic
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888

  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch, resource]
      exporters: [prometheus, debug]
```

### 1) processors 순서가 중요하다

`processors` 리스트는 **선언된 순서대로 실행된다.** `memory_limiter` 를 맨 앞에 두는 이유는, 과부하 상황에서 가공 작업을 하기 전에 거절해야 메모리를 아낄 수 있기 때문이다.

| 순서 | processor | 역할 |
| --- | --- | --- |
| 1 | `memory_limiter` | 과부하 시 조기 거절 |
| 2 | `batch` | 묶어서 내보내 네트워크 호출 감소 |
| 3 | `resource` | 레이블 가공 |

### 2) resource_to_telemetry_conversion

이 옵션을 켜지 않으면 `service.name` 같은 리소스 속성이 개별 메트릭의 레이블로 붙지 않고 `target_info` 라는 별도 메트릭으로만 노출된다. 그러면 PromQL 에서 `jvm_memory_used_bytes{service_name="order-api"}` 같은 질의가 불가능해지고, `target_info` 와 조인해야 한다.

대시보드를 서비스 단위로 나눌 거라면 켜두는 편이 편하다. 다만 레이블 카디널리티가 올라가므로 리소스 속성이 많을 때는 주의해야 한다.

### 3) 두 개의 포트를 구분하자

| 포트 | 내용 |
| --- | --- |
| 8889 | `prometheus` exporter — **애플리케이션 메트릭** |
| 8888 | `service.telemetry` — **Collector 자신의 메트릭** |

8888 의 `otelcol_receiver_accepted_metric_points`, `otelcol_exporter_send_failed_metric_points` 는 파이프라인이 정상인지 보는 지표다. 반드시 같이 수집해야 한다.

## 3단계 - Prometheus 설정

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    cluster: local
    env: dev

scrape_configs:
  # 애플리케이션 메트릭 (Collector 가 변환해 노출)
  - job_name: otel-collector-app
    static_configs:
      - targets: ["otel-collector:8889"]

  # Collector 자신의 상태
  - job_name: otel-collector-internal
    static_configs:
      - targets: ["otel-collector:8888"]

  # Prometheus 자신
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]
```

`scrape_interval` 과 Agent 의 `otel.metric.export.interval` 관계를 짚어둘 필요가 있다.

| 설정 | 값 | 의미 |
| --- | --- | --- |
| `otel.metric.export.interval` | 15s | Agent → Collector 로 내보내는 주기 |
| `scrape_interval` | 15s | Prometheus → Collector 로 긁는 주기 |

**export interval 이 scrape interval 보다 길면** 같은 값이 여러 번 긁히거나, Collector 가 들고 있는 값이 오래된 것일 수 있다. 반대로 export 가 훨씬 짧으면 중간 값이 버려진다. 대체로 비슷하게 맞추거나 export 를 조금 짧게 두는 편이 낫다.

## 4단계 - Grafana 설정

프로비저닝 파일로 데이터소스를 자동 등록하면 컨테이너를 띄울 때마다 UI 에서 설정할 필요가 없다.

`grafana/provisioning/datasources/prometheus.yaml`

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      timeInterval: 15s
      httpMethod: POST
```

### 1) 바로 쓸 수 있는 PromQL

Agent 가 보내주는 JVM 지표로 만들 수 있는 질의들이다.

```promql
# 힙 사용률
sum(jvm_memory_used_bytes{jvm_memory_type="heap"}) by (service_name)
  / sum(jvm_memory_limit_bytes{jvm_memory_type="heap"}) by (service_name)

# GC 소요 시간 비율 (초당 GC 에 쓴 시간)
sum(rate(jvm_gc_duration_seconds_sum[5m])) by (service_name, jvm_gc_name)

# 스레드 수
jvm_thread_count{service_name="order-api"}

# HTTP 요청 처리량 (초당)
sum(rate(http_server_request_duration_seconds_count[1m])) by (http_route, http_response_status_code)

# HTTP p99 레이턴시
histogram_quantile(0.99,
  sum(rate(http_server_request_duration_seconds_bucket[5m])) by (le, http_route))

# 5xx 비율
sum(rate(http_server_request_duration_seconds_count{http_response_status_code=~"5.."}[5m]))
  / sum(rate(http_server_request_duration_seconds_count[5m]))

# 파이프라인 건강 상태 — 내보내기 실패
rate(otelcol_exporter_send_failed_metric_points[5m])
```

메트릭 이름은 Agent 버전과 OTel semantic convention 버전에 따라 달라진다. `http_server_duration` 이던 것이 `http_server_request_duration` 으로 바뀐 전례가 있으므로, 대시보드를 만들기 전에 실제로 노출되는 이름을 확인해야 한다.

```bash
curl -s localhost:8889/metrics | grep -E '^(jvm|http)' | cut -d'{' -f1 | sort -u
```

### 2) 커뮤니티 대시보드

JVM 메트릭은 Grafana 공식 대시보드 저장소에 OTel 용으로 올라온 것들이 있다. 처음에는 가져와서 쓰고, 메트릭 이름이 맞지 않는 패널만 고치는 편이 빠르다. 다만 Micrometer 용 대시보드(`jvm_memory_used_bytes` 레이블이 `area="heap"`)와 OTel 용(`jvm_memory_type="heap"`)의 레이블 이름이 다르므로 확인이 필요하다.

## 전체 docker-compose

네 컨테이너를 한 번에 띄운다.

```yaml
services:
  app:
    build: .
    environment:
      OTEL_SERVICE_NAME: order-api
      OTEL_RESOURCE_ATTRIBUTES: service.namespace=commerce,deployment.environment=dev
      OTEL_METRICS_EXPORTER: otlp
      OTEL_TRACES_EXPORTER: none
      OTEL_LOGS_EXPORTER: none
      OTEL_EXPORTER_OTLP_PROTOCOL: grpc
      OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector:4317
      OTEL_METRIC_EXPORT_INTERVAL: 15000
    ports:
      - "8080:8080"
    depends_on:
      - otel-collector

  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.121.0
    command: ["--config=/etc/otel/config.yaml"]
    volumes:
      - ./otel-collector-config.yaml:/etc/otel/config.yaml:ro
    ports:
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP
      - "8889:8889"   # prometheus exporter (앱 메트릭)
      - "8888:8888"   # collector 자신의 메트릭

  prometheus:
    image: prom/prometheus:v3.8.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=15d
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prom-data:/prometheus
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:11.6.0
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - grafana-data:/var/lib/grafana
    ports:
      - "3000:3000"
    depends_on:
      - prometheus

volumes:
  prom-data:
  grafana-data:
```

**이미지 선택에 주의할 점이 하나 있다.** `otel/opentelemetry-collector` 가 아니라 `otel/opentelemetry-collector-contrib` 를 써야 한다. core 배포판에는 `prometheus` exporter 를 비롯한 상당수 컴포넌트가 빠져 있다.

### 1) 확인 순서

구간별로 끊어서 확인해야 문제 지점을 특정할 수 있다.

```bash
# 1. Collector 가 메트릭을 받았는가
curl -s localhost:8888/metrics | grep otelcol_receiver_accepted_metric_points

# 2. Collector 가 Prometheus 형식으로 노출하는가
curl -s localhost:8889/metrics | grep jvm_memory_used_bytes

# 3. Prometheus 가 타겟을 긁고 있는가
curl -s localhost:9090/api/v1/targets | python3 -m json.tool | grep -E '"health"|"scrapeUrl"'

# 4. Prometheus 에 데이터가 들어왔는가
curl -s 'localhost:9090/api/v1/query?query=jvm_memory_used_bytes' | python3 -m json.tool | head -30
```

1번이 0 이면 Agent 와 Collector 사이 문제, 2번이 비어 있으면 Collector 설정 문제, 3번이 `down` 이면 네트워크나 포트 문제, 4번만 비어 있으면 메트릭 이름 문제다.

## 메트릭 이름 변환 함정

![OTel 규약과 Prometheus 규약의 변환을 보여주는 그림. 왼쪽 OTel 측에서는 Agent 가 jvm.memory.used 라는 점으로 구분된 이름과 By 라는 단위 메타데이터, jvm.memory.type 과 service.name 속성을 보낸다. 오른쪽 Prometheus 측에서는 prometheus exporter 또는 OTLP receiver 의 변환을 거쳐 jvm_memory_used_bytes 라는 밑줄로 구분되고 단위가 이름에 붙은 형태가 되며, 레이블은 jvm_memory_type 과 job 이 되고 service.name 은 target_info 로 분리된다. 대시보드를 만들 때는 변환된 이름으로 질의해야 하며 원래 이름으로는 조회되지 않는다.](/assets/img/posts/otel-metrics/metric-naming.svg){: .normal width="880" height="300" }

두 표준의 명명 규칙이 다르기 때문에 어딘가에서 반드시 변환이 일어난다. 변환 규칙은 이렇다.

| 변환 | OTel | Prometheus |
| --- | --- | --- |
| 구분자 | `jvm.memory.used` | `jvm_memory_used` |
| 단위 | `unit: By` (메타데이터) | `_bytes` 접미사 |
| 단위 | `unit: s` | `_seconds` 접미사 |
| Counter | `http.server.requests` | `http_server_requests_total` |
| 속성 → 레이블 | `jvm.memory.type` | `jvm_memory_type` |
| 리소스 속성 | `service.name` | `target_info` 또는 레이블 승격 |

**가장 자주 겪는 혼란은 `add_metric_suffixes` 다.** 이 옵션이 `true`(기본값)면 단위 접미사가 붙고, `false` 면 붙지 않는다. 기존 Micrometer 기반 대시보드와 이름을 맞추려고 `false` 로 바꾸는 경우가 있는데, 그러면 OTel 쪽 표준 대시보드가 깨진다. 처음 구성할 때 정하고 바꾸지 않는 편이 낫다.

리소스 속성 처리도 선택이 필요하다.

| 방식 | PromQL | 카디널리티 |
| --- | --- | --- |
| `resource_to_telemetry_conversion: true` | `jvm_memory_used_bytes{service_name="order-api"}` | 높음 |
| 기본 (`target_info` 조인) | `jvm_memory_used_bytes * on(instance) group_left(service_name) target_info` | 낮음 |

서비스 수가 많지 않으면 앞쪽이 훨씬 쓰기 편하다.

## Kubernetes 에 올릴 때

docker-compose 구성을 그대로 옮기면 되지만 세 가지가 달라진다.

### 1) Agent 주입 방식

파드마다 Agent jar 를 넣는 방법은 셋이다.

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| 이미지에 포함 | 단순, 버전 고정 명확 | 이미지 재빌드 필요 |
| initContainer + emptyDir | 앱 이미지 불변 | 매니페스트가 복잡해진다 |
| OTel Operator 자동 주입 | 애노테이션 한 줄 | Operator 운영 부담 |

Operator 방식은 파드에 애노테이션만 붙이면 된다.

```yaml
metadata:
  annotations:
    instrumentation.opentelemetry.io/inject-java: "true"
```

서비스가 많으면 Operator 가 압도적으로 편하다. 몇 개뿐이면 이미지에 포함시키는 쪽이 운영 변수가 적다.

### 2) Collector 배치

| 형태 | 용도 |
| --- | --- |
| DaemonSet | 노드별 수집. 네트워크 홉이 짧고 노드 장애 영향이 국소적 |
| Deployment (gateway) | 중앙 집중. 테일 샘플링이나 집계가 필요할 때 |
| 둘 다 (agent + gateway) | 대규모. DaemonSet 이 받아 gateway 로 중계 |

처음에는 Deployment 하나로 시작해도 된다. 트래픽이 늘면 DaemonSet 을 앞단에 추가한다.

### 3) scrape 설정

Prometheus Operator 를 쓴다면 `ServiceMonitor` 로 선언한다.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: otel-collector
  labels:
    release: kube-prometheus-stack
spec:
  selector:
    matchLabels:
      app: otel-collector
  endpoints:
    - port: prometheus      # 8889 (앱 메트릭)
      interval: 15s
    - port: metrics         # 8888 (collector 자신)
      interval: 30s
```

Service 에 두 포트의 `name` 을 반드시 지정해야 한다. `ServiceMonitor` 는 포트 번호가 아니라 이름으로 참조한다.

## 문제가 생겼을 때

| 증상 | 확인할 것 |
| --- | --- |
| Collector 로그에 아무것도 안 찍힌다 | Agent 의 `otel.metrics.exporter` 가 `none` 이 아닌지 |
| `Connection refused` | 프로토콜과 포트 조합 (`grpc`=4317, `http/protobuf`=4318) |
| 404 가 찍힌다 | `OTEL_EXPORTER_OTLP_ENDPOINT` 에 `/v1/metrics` 를 중복으로 넣지 않았는지 |
| 8889 가 비어 있다 | `contrib` 이미지인지, 파이프라인 `exporters` 에 `prometheus` 가 있는지 |
| 메트릭은 있는데 서비스 구분이 안 된다 | `otel.service.name` 미설정, 또는 `resource_to_telemetry_conversion` 꺼짐 |
| PromQL 로 조회가 안 된다 | 변환된 이름 확인 — `curl :8889/metrics` |
| 값이 끊겨 보인다 | `scrape_interval` 과 `export.interval` 불일치 |
| Collector 메모리가 계속 는다 | `batch` 미설정, 또는 백엔드 장애로 큐 적재 |
| 레이블이 폭발했다 | 고카디널리티 속성 (user id, request id) 이 메트릭에 붙었는지 |

마지막 항목은 비용과 직결된다. 메트릭 레이블에 요청 ID 나 사용자 ID 가 들어가면 시계열 수가 폭발해 Prometheus 메모리가 터진다. Collector 의 `attributes` processor 로 걸러내는 것이 안전하다.

```yaml
processors:
  attributes/drop-high-cardinality:
    actions:
      - key: user.id
        action: delete
      - key: http.target        # 쿼리스트링이 포함되면 카디널리티가 높다
        action: delete
```

## 정리

**요약**

✔ OTel Java Agent 는 `-javaagent` 로 붙이기만 하면 **코드 수정 없이** JVM · HTTP · JDBC 메트릭을 뽑는다

✔ Agent → Collector 는 **push(OTLP)**, Collector → Prometheus 는 **pull(scrape)** 로 두는 A 안이 권장된다. Prometheus 의 `up` 메트릭과 staleness 처리를 잃지 않기 위해서다

✔ Collector 이미지는 **`-contrib`** 를 써야 `prometheus` exporter 가 들어 있다

✔ `processors` 는 선언 순서대로 실행된다. `memory_limiter` → `batch` → 나머지

✔ Collector 자신의 메트릭(8888)을 앱 메트릭(8889)과 **함께 수집**해야 파이프라인 고장을 알 수 있다

✔ OTel 이름(`jvm.memory.used`)과 Prometheus 이름(`jvm_memory_used_bytes`)은 다르다. 대시보드 전에 `curl :8889/metrics` 로 실제 이름을 확인한다

✔ 메트릭 레이블에 고카디널리티 속성이 들어가지 않도록 Collector 에서 걸러낸다

**구간별 점검 순서**

| 순서 | 명령 | 실패하면 |
| --- | --- | --- |
| 1 | `curl :8888/metrics \| grep receiver_accepted` | Agent ↔ Collector 구간 |
| 2 | `curl :8889/metrics \| grep jvm_` | Collector 설정 |
| 3 | `curl :9090/api/v1/targets` | 네트워크 · 포트 |
| 4 | `curl :9090/api/v1/query?query=...` | 메트릭 이름 |

## 📚 Reference

**OpenTelemetry**

- [Java agent configuration](https://opentelemetry.io/docs/zero-code/java/agent/configuration/)
- [Collector configuration](https://opentelemetry.io/docs/collector/configuration/)
- [Prometheus exporter (collector-contrib)](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/prometheusexporter)
- [OpenTelemetry Operator - Java auto-instrumentation](https://opentelemetry.io/docs/platforms/kubernetes/operator/automatic/)

**Prometheus**

- [Feature flags](https://prometheus.io/docs/prometheus/latest/feature_flags/)
- [OTLP receiver](https://prometheus.io/docs/guides/opentelemetry/)
- [Configuration - scrape_configs](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)

**Grafana**

- [Provision data sources](https://grafana.com/docs/grafana/latest/administration/provisioning/#data-sources)
