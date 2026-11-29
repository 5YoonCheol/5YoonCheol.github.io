---
title: "[JPA] N+1 문제, 왜 생기고 어떻게 잡나"
date: 2026-11-29 02:00:00 +0900
categories: [Backend, JPA]
tags: [jpa, hibernate, n-plus-one, fetch-join, spring-data-jpa]
---

JPA를 쓰다가 "목록 조회가 왜 이렇게 느리지" 하고 쿼리 로그를 켜보면 같은 모양의 SELECT가 수십 개 찍혀 있는 걸 보게 된다. 목록 하나 가져오는 데 쿼리 하나, 그 목록의 각 행마다 연관 엔티티를 가져오는 쿼리 N개. 그래서 N+1이다. JPA를 쓰는 프로젝트라면 거의 반드시 한 번은 만나는 문제고, 원인을 알면 잡는 것도 어렵지 않다. 왜 생기는지부터 해결 방법 몇 가지와 각각 언제 쓰는지 정리해보자.

---

### 1. 어떻게 생기나

주문과 회원이 다대일 관계라고 하자.

```java
@Entity
public class Order {
    @Id @GeneratedValue
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    private Member member;
    // ...
}
```

주문 목록을 조회해서 각 주문의 회원 이름을 출력한다.

```java
List<Order> orders = orderRepository.findAll();   // 쿼리 1번
for (Order order : orders) {
    System.out.println(order.getMember().getName()); // 주문마다 쿼리 1번씩
}
```

실행되는 쿼리는 이렇다.

```sql
SELECT * FROM orders;                      -- 1번
SELECT * FROM member WHERE id = 1;         -- N번 반복
SELECT * FROM member WHERE id = 2;
SELECT * FROM member WHERE id = 3;
...
```

`findAll()`은 주문만 가져온다. `member`는 지연 로딩(LAZY)이라 프록시 객체로 들어 있고, `getName()`을 호출하는 순간 실제 조회 쿼리가 나간다. 주문이 100건이면 쿼리가 101번 나간다. 로컬에서 데이터 몇 건으로 테스트할 때는 티가 안 나고, 운영에서 데이터가 쌓이면 드러난다.

즉시 로딩(EAGER)으로 바꾸면 해결될 것 같지만, `findAll()`처럼 JPQL로 조회하면 JPA는 먼저 주문을 가져온 다음 EAGER 설정을 보고 회원을 따로 가져온다. 결과는 똑같이 N+1이다. EAGER는 해결책이 아니고, 오히려 필요 없는 곳에서도 연관 엔티티를 매번 가져오게 만들어서 다른 문제를 만든다. 연관 관계는 LAZY로 두고, 필요한 곳에서 명시적으로 함께 가져오는 게 기본 전략이다.

---

### 2. 먼저 쿼리를 보자

고치기 전에 실제로 N+1이 나는지 확인해야 한다. 추측으로 고치면 다른 곳이 느려진다.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        format_sql: true
logging:
  level:
    org.hibernate.SQL: debug
```

이렇게 두면 실행되는 SQL이 로그에 찍힌다. 목록 API를 한 번 호출했을 때 같은 모양의 SELECT가 반복되면 N+1이다.

더 정확히 보려면 Hibernate 통계를 켠다.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        generate_statistics: true
```

요청 단위로 실행된 쿼리 수가 나오니, "이 API는 쿼리 3개가 정상인데 지금 53개 나간다"처럼 수치로 잡을 수 있다. 통계는 비용이 있으니 운영에서는 끄고 개발이나 테스트에서만 켠다.

테스트 코드에서 쿼리 수를 검증하는 방법도 있다. 통계 객체에서 쿼리 실행 횟수를 꺼내 단언하면, 누가 나중에 코드를 바꿔 N+1을 다시 만들었을 때 테스트가 잡아준다.

---

### 3. 해결 1: 페치 조인

가장 직접적인 방법이다. JPQL에서 연관 엔티티를 조인해서 한 번에 가져온다.

```java
@Query("SELECT o FROM Order o JOIN FETCH o.member")
List<Order> findAllWithMember();
```

```sql
SELECT o.*, m.* FROM orders o INNER JOIN member m ON o.member_id = m.id;  -- 1번
```

쿼리 한 번으로 끝난다. `@ManyToOne`, `@OneToOne`처럼 "하나"를 가져오는 관계에서는 이걸 쓰면 거의 끝이다.

주의할 점이 두 가지 있다.

**컬렉션 페치 조인은 중복과 페이징 문제가 있다.** 주문 하나에 주문 상품이 여러 개인 `@OneToMany`를 페치 조인하면, SQL 결과는 주문 상품 수만큼 행이 늘어난다. JPA는 이걸 엔티티 기준으로 합쳐주지만(Hibernate 6부터는 자동으로 중복이 제거된다), 여기에 페이징을 걸면 DB에서 자르는 게 아니라 전체를 메모리에 올려서 자른다. 경고 로그가 찍히고, 데이터가 많으면 메모리가 터진다. 컬렉션은 페치 조인과 페이징을 함께 쓰지 않는다.

**컬렉션 페치 조인은 한 번에 하나만.** 둘 이상의 컬렉션을 동시에 페치 조인하면 결과가 곱으로 늘어나서 Hibernate가 예외를 던지거나 데이터가 뻥튀기된다.

---

### 4. 해결 2: 배치 사이즈

컬렉션이거나 페이징이 필요한 경우에 쓰는 방법이다. 지연 로딩이 일어날 때 한 건씩 가져오는 대신, 여러 건을 IN 절로 묶어서 가져온다.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

```sql
SELECT * FROM orders LIMIT 20;                              -- 1번
SELECT * FROM member WHERE id IN (1, 2, 3, ..., 20);        -- 1번 (최대 100개씩)
```

N+1이 1+1로 줄어든다. 데이터가 배치 크기를 넘으면 그만큼 나뉘어 나가니 1+(N/100)이다. 페이징과 같이 쓸 수 있고, 컬렉션에도 적용된다. 전역 설정 하나로 프로젝트 전체에 걸리니 가장 손이 덜 간다.

특정 엔티티나 컬렉션에만 다르게 주고 싶으면 `@BatchSize(size = 50)`을 해당 필드나 클래스에 붙인다.

배치 크기는 100에서 1000 사이가 보통이다. 너무 크면 IN 절이 길어져 DB가 부담스럽고, 너무 작으면 쿼리 수가 늘어난다. DB마다 IN 절 파라미터 개수 제한이 있으니(Oracle은 1000개) 그 안에서 잡는다.

실용적인 조합은 이렇다. `@ManyToOne`과 `@OneToOne`은 페치 조인으로 한 번에 가져오고, `@OneToMany` 컬렉션은 배치 사이즈로 처리한다. 페이징이 있는 목록 API는 거의 이 조합으로 해결된다.

---

### 5. 해결 3: @EntityGraph

페치 조인을 JPQL 없이 어노테이션으로 선언하는 방식이다. Spring Data JPA의 메서드 이름 쿼리와 함께 쓸 수 있다.

```java
@EntityGraph(attributePaths = {"member"})
List<Order> findByStatus(OrderStatus status);
```

내부적으로는 페치 조인과 비슷하게 동작해서 같은 주의점이 적용된다. 다만 기본이 LEFT OUTER JOIN이라, 연관 엔티티가 없는 행도 포함된다. 쿼리를 직접 쓰지 않아도 되니 간단한 경우에 편하다.

---

### 6. 해결 4: DTO로 직접 조회

화면에 필요한 게 주문 번호와 회원 이름 두 컬럼뿐인데 엔티티 두 개를 통째로 가져오는 건 낭비다. 필요한 컬럼만 DTO로 바로 조회한다.

```java
@Query("SELECT new com.example.OrderSummary(o.id, m.name) " +
       "FROM Order o JOIN o.member m")
List<OrderSummary> findSummaries();
```

조회 전용 화면이나 통계처럼 엔티티 변경이 필요 없는 곳에서는 이게 가장 가볍다. 영속성 컨텍스트에 엔티티가 올라가지 않으니 메모리도 덜 쓴다. 다만 조회 결과를 수정해서 저장할 수는 없다.

프로젝트가 커지면 "명령은 엔티티로, 조회는 DTO로" 나누는 쪽으로 가게 되는데, 그 시작점이 여기다.

---

### 7. 언제 뭘 쓰나

| 상황 | 방법 |
|------|------|
| `@ManyToOne`, `@OneToOne` 함께 조회 | 페치 조인 또는 `@EntityGraph` |
| `@OneToMany` 컬렉션 함께 조회, 페이징 없음 | 페치 조인 (컬렉션 하나만) |
| 컬렉션 함께 조회, 페이징 있음 | ToOne은 페치 조인 + 컬렉션은 배치 사이즈 |
| 전체적으로 안전망 | `default_batch_fetch_size` 전역 설정 |
| 조회 전용, 컬럼 몇 개만 필요 | DTO 직접 조회 |

`default_batch_fetch_size`는 어느 프로젝트든 켜두는 게 좋다. 놓친 N+1을 1+1로 바꿔주는 안전망이라서, 이것만 켜도 최악의 상황은 피한다.

---

### 8. 같이 알아둘 것

**OSIV.** Spring Boot는 기본으로 `spring.jpa.open-in-view=true`라서 요청이 끝날 때까지 영속성 컨텍스트가 살아 있고, 컨트롤러나 뷰에서 지연 로딩이 된다. 편하지만 N+1이 서비스 계층 밖에서 조용히 일어나고, 커넥션도 그만큼 오래 잡는다. API 서버라면 끄고 서비스 계층 안에서 필요한 데이터를 다 가져오는 쪽이 문제가 어디서 나는지 명확하다. 끄면 컨트롤러에서 지연 로딩 시 예외가 나니, 그 예외가 곧 "여기서 N+1 날 뻔했다"는 신호다.

**연관 관계는 LAZY가 기본.** `@ManyToOne`과 `@OneToOne`은 JPA 기본값이 EAGER다. 명시적으로 `fetch = FetchType.LAZY`를 붙여야 한다. 모든 연관 관계를 LAZY로 두고 필요한 곳에서 가져오는 게 N+1을 다루는 전제다.

---

### 정리

N+1은 지연 로딩의 자연스러운 결과라서 JPA를 쓰면 피할 수 없다. 대신 잡는 방법은 정해져 있다. 쿼리 로그로 확인하고, ToOne은 페치 조인, 컬렉션은 배치 사이즈, 조회 전용은 DTO. 그리고 `default_batch_fetch_size`를 켜서 놓친 곳의 안전망을 둔다. 쿼리 수를 세는 테스트까지 있으면 나중에 다시 생겨도 바로 잡힌다.
