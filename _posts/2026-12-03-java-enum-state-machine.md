---
title: "[Java] 상태 전이를 enum 하나에 모으기: if 분기 대신 상태 머신"
date: 2026-12-03 02:00:00 +0900
categories: [Backend, Java]
tags: [java, enum, state-machine, domain-model, spring]
---

주문, 결제, 배송, 게시글 승인처럼 "상태"를 가진 도메인은 어디에나 있다. 처음에는 상태 필드 하나와 `if (status == PAID)` 몇 줄로 시작한다. 그런데 상태가 다섯 개, 전이가 열 개를 넘어가면 그 if문이 서비스 계층 곳곳에 퍼지고, 어느 상태에서 어느 상태로 갈 수 있는지를 코드 어디에서도 한눈에 볼 수 없게 된다. "취소된 주문이 배송 중으로 바뀌었다" 같은 버그는 거의 전부 여기서 나온다. 상태와 전이를 한 곳에 모으는 방법을 enum부터 시작해서 정리해보자.

---

### 1. 흩어진 if문이 만드는 문제

주문 서비스에서 흔히 보는 모양이다.

```java
public void cancel(Long orderId) {
    Order order = findOrder(orderId);
    if (order.getStatus() == OrderStatus.SHIPPED
            || order.getStatus() == OrderStatus.DELIVERED) {
        throw new IllegalStateException("배송 이후에는 취소할 수 없습니다");
    }
    order.setStatus(OrderStatus.CANCELLED);
}

public void ship(Long orderId) {
    Order order = findOrder(orderId);
    if (order.getStatus() != OrderStatus.PAID) {
        throw new IllegalStateException("결제 완료 상태에서만 배송할 수 있습니다");
    }
    order.setStatus(OrderStatus.SHIPPED);
}
```

메서드 두 개면 문제없어 보인다. 그런데 상태가 `PENDING`, `PAID`, `PREPARING`, `SHIPPED`, `DELIVERED`, `CANCELLED`, `REFUNDED`로 늘고, 전이 메서드가 그만큼 생기면 세 가지가 어긋나기 시작한다.

- 규칙이 메서드마다 따로 적혀 있어서, 새 상태를 추가할 때 어느 메서드의 if문을 고쳐야 하는지 전부 찾아야 한다. 하나 놓치면 그게 버그다.
- `setStatus`가 열려 있으니 검증을 거치지 않고 상태를 바꾸는 코드가 어딘가에서 생긴다. 관리자 기능이나 배치에서 특히 그렇다.
- "이 도메인에서 가능한 상태 전이가 뭐냐"는 질문에 답하려면 코드 전체를 읽어야 한다. 기획서와 코드가 서로 다른 전이 표를 가지게 된다.

해결의 방향은 하나다. 전이 규칙을 한 곳에 적고, 상태 변경은 그 규칙을 거쳐야만 일어나게 만든다.

---

### 2. enum에 전이 규칙을 넣기

Java의 enum은 상수 모음이 아니라 클래스다. 필드와 메서드를 가질 수 있으니, 각 상태가 "다음으로 갈 수 있는 상태"를 들고 있게 만든다.

```java
public enum OrderStatus {
    PENDING, PAID, PREPARING, SHIPPED, DELIVERED, CANCELLED, REFUNDED;

    private Set<OrderStatus> next = Set.of();

    static {
        PENDING.next   = EnumSet.of(PAID, CANCELLED);
        PAID.next      = EnumSet.of(PREPARING, CANCELLED);
        PREPARING.next = EnumSet.of(SHIPPED, CANCELLED);
        SHIPPED.next   = EnumSet.of(DELIVERED);
        DELIVERED.next = EnumSet.of(REFUNDED);
        // CANCELLED, REFUNDED는 종료 상태. 갈 곳이 없다.
    }

    public boolean canTransitionTo(OrderStatus target) {
        return next.contains(target);
    }

    public OrderStatus transitionTo(OrderStatus target) {
        if (!canTransitionTo(target)) {
            throw new IllegalStateException(
                String.format("%s에서 %s로 바꿀 수 없습니다", this, target));
        }
        return target;
    }
}
```

전이를 `static` 블록에서 채우는 이유는 enum 상수의 생성자 안에서는 아직 만들어지지 않은 다른 상수를 참조할 수 없기 때문이다. `PENDING`의 생성자에서 `PAID`를 쓰면 컴파일 에러가 난다. 그래서 상수를 전부 만든 뒤 static 블록에서 연결한다.

이제 전이 표가 한 화면에 들어온다. 기획서의 상태 다이어그램과 이 static 블록을 나란히 두고 비교하면 빠진 게 바로 보인다. 새 상태를 추가하면 여기 한 곳만 고치면 된다.

---

### 3. 상태 변경은 엔티티의 메서드로

규칙을 enum에 모았으면, 다음은 그 규칙을 우회할 수 없게 만드는 일이다. `setStatus`를 없애고, 의미 있는 이름의 메서드로 바꾼다.

```java
@Entity
public class Order {

    @Enumerated(EnumType.STRING)
    private OrderStatus status = OrderStatus.PENDING;

    public void pay() {
        this.status = status.transitionTo(OrderStatus.PAID);
    }

    public void ship() {
        this.status = status.transitionTo(OrderStatus.SHIPPED);
    }

    public void cancel() {
        this.status = status.transitionTo(OrderStatus.CANCELLED);
    }
    // ...
}
```

서비스 코드는 이렇게 줄어든다.

```java
public void cancel(Long orderId) {
    Order order = findOrder(orderId);
    order.cancel();   // 안 되는 상태면 여기서 예외
}
```

상태 검증이 서비스에서 사라지고, 엔티티 안으로 들어갔다. 어떤 경로로 호출되든(API, 배치, 관리자 화면) 같은 규칙을 거친다. "취소 가능한 상태인가"를 서비스가 아니라 주문 자신이 안다는 점에서, 이게 도메인 모델에 로직을 둔다는 말의 가장 작은 실천이기도 하다.

`@Enumerated(EnumType.STRING)`을 꼭 붙이자. 기본값인 `ORDINAL`은 enum의 순서 번호(0, 1, 2…)를 저장하는데, 나중에 상수 사이에 새 상태를 끼워 넣으면 기존 데이터의 의미가 전부 바뀐다. 문자열로 저장하면 공간은 조금 더 쓰지만 이 사고는 막는다.

---

### 4. 전이에 조건이 붙을 때

실제 규칙은 "어느 상태에서 어느 상태로"만으로 끝나지 않는 경우가 많다. 결제 완료 후에도 24시간 안에만 취소 가능하다거나, 부분 배송된 주문은 전체 취소가 안 된다거나. 이런 조건은 상태 전이 표에 넣을 수 없다.

이때는 역할을 나눈다. "상태 관점에서 가능한가"는 enum이 보고, "비즈니스 조건상 가능한가"는 엔티티 메서드가 본다.

```java
public void cancel(LocalDateTime now) {
    if (status == OrderStatus.PAID && paidAt.plusHours(24).isBefore(now)) {
        throw new IllegalStateException("결제 후 24시간이 지나 취소할 수 없습니다");
    }
    this.status = status.transitionTo(OrderStatus.CANCELLED);
}
```

조건 검사를 먼저 하고, 그다음 전이 표를 통과시킨다. 이렇게 두면 enum은 순수한 전이 표로 남아 읽기 쉽고, 조건은 해당 전이 메서드 하나에만 붙어 있어서 어디를 봐야 할지 분명하다.

전이 때마다 부수 효과(알림 발송, 재고 복구, 포인트 환급)가 필요하면 엔티티 메서드 안에서 직접 호출하지 말고 도메인 이벤트를 발행하는 쪽이 낫다. 엔티티가 메일 서버를 알게 되면 테스트가 어려워진다. Spring이라면 `@DomainEvents`나 `ApplicationEventPublisher`로 "주문이 취소됐다"는 사실만 알리고, 뭘 할지는 리스너가 정한다.

---

### 5. 전이 표를 테스트하기

규칙이 한 곳에 모였으니 테스트도 한 곳에서 할 수 있다. 가능한 전이와 불가능한 전이를 전부 표로 적고 돌린다.

```java
@ParameterizedTest
@CsvSource({
    "PENDING, PAID, true",
    "PENDING, SHIPPED, false",
    "PAID, PREPARING, true",
    "SHIPPED, CANCELLED, false",
    "CANCELLED, PAID, false",
})
void 상태_전이_규칙(OrderStatus from, OrderStatus to, boolean expected) {
    assertThat(from.canTransitionTo(to)).isEqualTo(expected);
}
```

더 나아가면 "종료 상태에서는 어디로도 갈 수 없다", "모든 상태는 종료 상태 중 하나에 도달할 수 있다" 같은 성질을 전체 enum을 순회하면서 검증할 수도 있다. 상태가 늘어나도 테스트를 고칠 필요 없이 자동으로 포함된다.

이 테스트가 있으면 기획이 바뀌어 전이 표를 수정할 때 "뭐가 바뀌었는지"가 테스트 diff로 남는다.

---

### 6. 더 복잡해지면

상태가 열 개를 넘고, 같은 이벤트가 상태에 따라 다른 결과를 내고, 전이마다 가드 조건과 액션이 여럿 붙으면 enum 하나로는 벅차다. 그때 선택지는 두 가지다.

**이벤트 중심으로 바꾸기.** "PAID로 바꿔라"가 아니라 "결제 완료 이벤트가 왔다"를 입력으로 받고, 현재 상태와 이벤트의 조합으로 다음 상태를 정한다. `Map<State, Map<Event, State>>` 형태의 표가 되고, 같은 이벤트가 상태마다 다르게 처리되는 걸 자연스럽게 표현한다.

**라이브러리 쓰기.** Spring Statemachine처럼 상태, 이벤트, 가드, 액션을 선언적으로 구성하는 도구가 있다. 상태 머신을 영속화하거나 계층 상태(상태 안의 상태)가 필요하면 고려할 만하다. 다만 설정 코드 양이 상당하고 디버깅이 번거로워서, 주문 상태 일곱 개 정도에 쓰는 건 과하다.

경험적으로 대부분의 백엔드 도메인은 2~5번의 enum 방식으로 충분하다. 라이브러리는 enum으로 하다가 진짜 한계를 느낄 때 가는 곳이고, 처음부터 들고 시작할 이유는 거의 없다.

---

### 정리

| 단계 | 하는 일 |
|------|------|
| 전이 표 | enum이 "다음으로 갈 수 있는 상태"를 들고 있게 한다 |
| 변경 경로 | `setStatus`를 없애고 `pay()`, `cancel()` 같은 메서드만 남긴다 |
| 조건 | 상태 관점은 enum, 비즈니스 조건은 엔티티 메서드, 부수 효과는 이벤트로 |
| 저장 | `@Enumerated(EnumType.STRING)` |
| 테스트 | 전이 표 전체를 파라미터 테스트로 |

상태 관련 버그는 대부분 "이 전이가 가능한지"를 판단하는 코드가 여러 곳에 흩어져 있어서 생긴다. 한 곳에 모으고, 그 한 곳을 거치지 않으면 상태가 바뀌지 않게 만드는 것으로 대부분 끝난다. 그 한 곳으로 enum은 충분히 좋은 출발점이다.
