---
title: "[DevOps] 로그를 검색 가능하게: 구조화 로깅과 요청 추적 ID"
date: 2026-12-17 02:00:00 +0900
categories: [DevOps, Observability]
tags: [logging, mdc, trace-id, structured-logging, spring-boot, observability]
---

장애가 나면 로그부터 본다. 그런데 막상 열어보면 여러 요청의 로그 줄이 시간순으로 뒤섞여 있고, "이 에러가 어느 요청에서 났는지"를 알아내려면 앞뒤 줄을 눈으로 맞춰봐야 한다. 서버가 여러 대면 더하다. 로그를 많이 남기는 게 문제가 아니라, 남긴 로그를 나중에 찾을 수 있게 남기지 않은 게 문제다. 요청마다 추적 ID를 붙이고, 로그를 사람이 읽는 문장이 아니라 기계가 파싱하는 형식으로 남기면 이 문제의 대부분이 해결된다. Spring Boot 기준으로 어떻게 하는지 정리해보자.

---

### 1. 지금 로그의 문제

흔한 로그는 이렇게 생겼다.

```text
2026-12-17 02:00:01.123  INFO 12345 --- [nio-8080-exec-3] c.e.OrderService : 주문 생성 시작 memberId=42
2026-12-17 02:00:01.125  INFO 12345 --- [nio-8080-exec-7] c.e.OrderService : 주문 생성 시작 memberId=17
2026-12-17 02:00:01.201 ERROR 12345 --- [nio-8080-exec-3] c.e.PaymentClient : 결제 승인 실패
2026-12-17 02:00:01.203  INFO 12345 --- [nio-8080-exec-7] c.e.OrderService : 주문 생성 완료 orderId=9001
```

세 번째 줄의 결제 실패는 누구 주문이었나. 스레드 이름 `exec-3`을 보고 첫 줄과 연결할 수 있지만, 스레드는 요청이 끝나면 다음 요청에 재사용되니 몇 초만 지나도 믿을 수 없다. 비동기 처리로 스레드가 바뀌면 그마저도 끊긴다. 서버가 세 대면 세 파일에서 찾아야 한다.

두 번째 문제는 형식이다. `memberId=42`는 사람이 쓴 문장 안에 끼어 있어서, 로그 수집 시스템에서 "memberId가 42인 로그"를 찾으려면 정규식을 짜야 한다. 다른 개발자가 `member_id: 42`라고 쓰면 그 정규식은 못 찾는다.

---

### 2. 요청 추적 ID

요청이 들어올 때 고유한 ID를 하나 만들고, 그 요청을 처리하는 동안 남는 모든 로그에 그 ID를 찍는다. 이러면 ID 하나로 검색해서 그 요청의 전체 흐름을 한 번에 본다.

Java 로깅 라이브러리에는 이걸 위한 MDC(Mapped Diagnostic Context)가 있다. 스레드에 묶인 키-값 저장소라서, 요청 시작 시 값을 넣어두면 그 스레드에서 찍히는 모든 로그에 자동으로 붙는다.

```java
@Component
public class TraceIdFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String traceId = request.getHeader("X-Request-Id");
        if (traceId == null || traceId.isBlank()) {
            traceId = UUID.randomUUID().toString().replace("-", "").substring(0, 16);
        }
        MDC.put("traceId", traceId);
        response.setHeader("X-Request-Id", traceId);
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear();
        }
    }
}
```

로그 패턴에 `%X{traceId}`를 넣으면 찍힌다.

```yaml
logging:
  pattern:
    console: "%d{HH:mm:ss.SSS} %5p [%X{traceId:-}] %logger{36} : %msg%n"
```

```text
02:00:01.123  INFO [a3f9c2e1b7d04f58] c.e.OrderService : 주문 생성 시작 memberId=42
02:00:01.125  INFO [7e21d0a4c9b3f612] c.e.OrderService : 주문 생성 시작 memberId=17
02:00:01.201 ERROR [a3f9c2e1b7d04f58] c.e.PaymentClient : 결제 승인 실패
```

이제 결제 실패가 어느 요청인지 바로 보인다. 응답 헤더에도 같은 ID를 돌려주면, 사용자가 "에러 났어요"라고 할 때 그 ID를 받아서 바로 찾을 수 있다. 프론트엔드가 에러 화면에 이 ID를 표시하게 해두면 문의 대응이 한결 빨라진다.

`finally`에서 `MDC.clear()`를 꼭 한다. 스레드는 재사용되므로, 지우지 않으면 다음 요청이 이전 요청의 ID를 달고 나간다.

---

### 3. 스레드가 바뀌면 끊긴다

MDC는 스레드에 묶여 있다. `@Async`로 다른 스레드에서 실행하거나, `CompletableFuture`로 넘기거나, 스레드 풀에 작업을 던지면 거기서 찍는 로그에는 traceId가 없다.

Spring의 `TaskDecorator`로 작업을 넘길 때 MDC를 복사해주면 된다.

```java
public class MdcTaskDecorator implements TaskDecorator {
    @Override
    public Runnable decorate(Runnable runnable) {
        Map<String, String> context = MDC.getCopyOfContextMap();
        return () -> {
            if (context != null) MDC.setContextMap(context);
            try {
                runnable.run();
            } finally {
                MDC.clear();
            }
        };
    }
}
```

```java
@Bean
public ThreadPoolTaskExecutor taskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setTaskDecorator(new MdcTaskDecorator());
    // ...
    return executor;
}
```

Spring Boot가 자동 구성하는 기본 executor에도 `spring.task.execution` 설정 대신 이렇게 빈을 직접 등록하면 적용된다. 메시지 큐 컨슈머나 스케줄러처럼 HTTP 요청 밖에서 시작하는 작업은 필터를 안 거치니, 그쪽 진입점에서 따로 ID를 만들어 MDC에 넣어야 한다. 메시지에 traceId를 헤더로 실어 보내고 컨슈머가 꺼내 쓰면 발행 쪽과 소비 쪽이 하나로 이어진다.

---

### 4. 서비스가 여러 개면

서비스 A가 서비스 B를 호출할 때 A의 traceId를 B에 넘기면, 두 서비스 로그를 같은 ID로 묶어 볼 수 있다. 2번의 필터가 `X-Request-Id` 헤더를 먼저 보는 이유가 이거다. 호출하는 쪽에서 헤더에 실어 보내면 받는 쪽이 그대로 쓴다.

직접 만들어도 되지만, 이 영역은 표준과 라이브러리가 이미 있다. W3C Trace Context 표준의 `traceparent` 헤더가 서비스 간 전파 형식을 정의하고, Spring Boot 3부터는 Micrometer Tracing이 이걸 처리한다.

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'io.micrometer:micrometer-tracing-bridge-otel'
```

이걸 넣으면 요청마다 traceId와 spanId가 자동으로 만들어져 MDC에 들어가고, `RestClient`나 `WebClient`로 다른 서비스를 호출할 때 헤더로 전파되고, 받는 쪽에서 꺼내 쓴다. 로그 패턴도 Spring Boot가 알아서 `[서비스명,traceId,spanId]` 형태로 바꿔준다. 2번의 필터를 직접 만들 필요가 없어진다.

서비스가 하나뿐이면 직접 만든 필터로 충분하고, 둘 이상이거나 나중에 분산 추적 도구(Zipkin, Tempo 등)까지 붙일 생각이면 처음부터 Micrometer Tracing을 쓰는 게 낫다.

---

### 5. 구조화 로깅

추적 ID로 "어느 요청"은 해결했다. 다음은 "어떤 값"을 찾는 문제다. 로그를 문장이 아니라 JSON으로 남기면 로그 수집 시스템이 필드 단위로 색인하고, `memberId:42`로 바로 검색한다.

Spring Boot 3.4부터는 설정 하나로 켤 수 있다.

```yaml
logging:
  structured:
    format:
      console: ecs
```

```json
{"@timestamp":"2026-12-16T17:00:01.123Z","log.level":"INFO","message":"주문 생성 시작","traceId":"a3f9c2e1b7d04f58","log.logger":"com.example.OrderService","process.thread.name":"http-nio-8080-exec-3","ecs.version":"8.11"}
```

`ecs`는 Elastic Common Schema 형식이고, `logstash` 형식도 고른다. MDC에 넣은 값은 자동으로 필드가 된다. 그 이전 버전이면 `logstash-logback-encoder` 라이브러리를 붙여서 같은 걸 한다.

메시지 안에 값을 끼워 넣는 대신 필드로 빼는 습관이 같이 필요하다.

```java
// 값이 메시지 문자열 안에 묻힌다
log.info("주문 생성 시작 memberId={} amount={}", memberId, amount);

// 값이 JSON 필드로 나간다 (SLF4J 2.x fluent API)
log.atInfo()
   .setMessage("주문 생성 시작")
   .addKeyValue("memberId", memberId)
   .addKeyValue("amount", amount)
   .log();
```

모든 로그를 이렇게 바꿀 필요는 없다. 나중에 검색 조건이 될 값(회원 ID, 주문 ID, 외부 API 응답 코드)만 필드로 빼고, 나머지는 메시지로 둬도 된다.

로컬 개발에서는 JSON 로그가 읽기 불편하다. 프로파일로 나눠서 로컬은 기존 패턴, 운영은 JSON으로 두는 게 보통이다.

---

### 6. 남기지 말아야 할 것

로그가 검색 가능해지면 반대로 위험도 커진다. 비밀번호, 토큰, 카드번호, 주민번호 같은 값이 필드로 들어가면 로그 시스템에서 바로 검색된다. 요청 본문을 통째로 찍는 코드가 특히 위험하다. 로그인 요청의 본문에는 비밀번호가 있다.

원칙은 식별자는 남기고 내용은 남기지 않는 것이다. 회원 ID는 남기되 이메일이나 이름은 남기지 않고, 주문 ID는 남기되 배송지 주소는 남기지 않는다. 디버깅에 본문이 꼭 필요하면 마스킹한 뒤 남기고, 그것도 개발 환경에만 한정한다. 로그 보존 기간도 정해둔다. 회사 보안 규정이 있으면 그걸 따르고, 없으면 "이 로그가 유출되면 어떤 피해가 있나"를 기준으로 판단한다.

---

### 정리

| 단계 | 하는 일 |
|------|------|
| 추적 ID | 필터에서 요청마다 발급해 MDC에 넣고, 응답 헤더로도 돌려주기 |
| 스레드 전환 | `TaskDecorator`로 MDC 복사. 큐·스케줄러 진입점은 따로 처리 |
| 서비스 간 | 헤더로 전파. 둘 이상이면 Micrometer Tracing으로 |
| 구조화 | 운영은 JSON 출력, 검색할 값은 메시지가 아니라 필드로 |
| 보안 | 식별자만 남기고 개인정보·비밀값은 남기지 않기 |

로그는 쓸 때가 아니라 찾을 때 가치가 생긴다. 추적 ID 하나와 JSON 출력 설정 한 줄로 "장애 원인 찾는 데 한 시간"이 "ID로 검색해서 5분"이 되는 경우가 많다. 서비스가 작을 때 해두는 게 가장 싸다.
