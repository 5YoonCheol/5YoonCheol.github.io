---
title: "[Database] 같은 행을 동시에 고치면: 낙관적 락과 비관적 락, 그리고 원자적 UPDATE"
date: 2026-12-24 02:00:00 +0900
categories: [Database, MySQL]
tags: [mysql, innodb, lock, optimistic-lock, pessimistic-lock, jpa, concurrency]
---

재고가 1개 남은 상품에 두 사람이 동시에 주문 버튼을 눌렀다. 두 요청 모두 "재고 1개 확인 → 1 빼기 → 저장"을 거쳤고, 둘 다 성공했고, 재고는 -1이 됐다. 트랜잭션을 걸었는데도 그렇다. 이 문제는 재고뿐 아니라 포인트 차감, 좌석 예약, 조회수 증가, 계좌 잔액처럼 "읽고 계산해서 다시 쓰는" 모든 곳에서 생긴다. 왜 트랜잭션만으로 안 막히는지, 막는 방법 세 가지와 각각 언제 쓰는지 정리해보자.

---

### 1. 트랜잭션이 있는데 왜 깨지나

흔한 코드다.

```java
@Transactional
public void order(Long productId) {
    Product product = productRepository.findById(productId).orElseThrow();
    if (product.getStock() < 1) {
        throw new IllegalStateException("재고 없음");
    }
    product.setStock(product.getStock() - 1);   // 커밋 시점에 UPDATE
}
```

두 트랜잭션이 이렇게 겹친다.

```text
트랜잭션 A                      트랜잭션 B
SELECT stock → 1
                                SELECT stock → 1
stock >= 1, 통과
                                stock >= 1, 통과
UPDATE stock = 0
COMMIT
                                UPDATE stock = 0   (B가 계산한 1-1)
                                COMMIT
```

MySQL InnoDB의 기본 격리 수준인 REPEATABLE READ에서 일반 SELECT는 락을 잡지 않는다. 트랜잭션 시작 시점의 스냅샷을 읽을 뿐이다. 그래서 A와 B 모두 1을 읽고, 각자 0을 쓴다. 마지막에 쓴 쪽이 이긴다. 두 번 차감됐는데 결과는 한 번 차감이다. 반대 상황(둘 다 성공해서 -1)은 애플리케이션이 읽은 값으로 검증했기 때문에 생긴다. 어느 쪽이든 "읽은 값이 쓸 때까지 그대로일 것"이라는 가정이 깨진 것이다.

이걸 lost update라고 부른다. 트랜잭션은 각 트랜잭션 안의 작업을 원자적으로 만들지만, "A가 읽은 뒤 B가 쓰지 못하게" 하지는 않는다. 그건 따로 해야 한다.

---

### 2. 방법 1: 비관적 락

읽을 때부터 "나 이거 고칠 거니까 건드리지 마"라고 잠근다. SQL로는 `SELECT ... FOR UPDATE`다.

```java
public interface ProductRepository extends JpaRepository<Product, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT p FROM Product p WHERE p.id = :id")
    Optional<Product> findByIdForUpdate(@Param("id") Long id);
}
```

```sql
SELECT * FROM product WHERE id = 1 FOR UPDATE;
```

A가 이 쿼리로 행을 읽으면, B의 같은 쿼리는 A가 커밋하거나 롤백할 때까지 기다린다. A가 커밋하면 B는 그제야 A가 바꾼 값(0)을 읽고, 검증에서 걸려 "재고 없음"을 낸다.

확실하고 단순하다. 충돌이 잦은 곳, 실패하면 안 되는 곳(결제, 잔액)에 맞다. 대신 세 가지를 신경 써야 한다.

**락은 트랜잭션이 끝날 때까지 유지된다.** 락을 잡은 채로 외부 API를 호출하거나 느린 작업을 하면 그동안 다른 요청이 전부 대기한다. 커넥션 풀 글에서 "트랜잭션 안에서 외부 호출 금지"라고 했던 게 여기서는 더 심각해진다. 락 구간은 읽기 → 검증 → 쓰기만 남기고 최대한 짧게.

**WHERE 절이 인덱스를 타야 한다.** InnoDB의 행 락은 인덱스 레코드에 걸린다. 인덱스 없는 컬럼으로 `FOR UPDATE`를 하면 스캔한 모든 행에 락이 걸려서 사실상 테이블 락이 된다. PK나 유니크 인덱스로 한 행만 집는지 확인한다.

**데드락.** A가 상품 1을 잠그고 상품 2를 기다리는데, B는 상품 2를 잠그고 상품 1을 기다리면 둘 다 멈춘다. InnoDB가 감지해서 한쪽을 롤백시키지만(`Deadlock found when trying to get lock`), 에러가 난 건 마찬가지다. 여러 행을 잠글 때는 항상 같은 순서(예: ID 오름차순)로 잠그면 피할 수 있다. 장바구니 주문처럼 상품 여러 개를 한 번에 차감하면 꼭 정렬하고 시작한다.

대기 시간 상한도 둔다. 기본값으로 두면 InnoDB의 `innodb_lock_wait_timeout`(기본 50초)까지 기다린다. JPA에서는 `@QueryHints`로 `jakarta.persistence.lock.timeout`을 주거나, MySQL 8이면 `FOR UPDATE NOWAIT`(바로 실패)나 `SKIP LOCKED`(잠긴 행 건너뛰기)를 쓸 수 있다. `SKIP LOCKED`는 작업 큐 테이블에서 여러 워커가 서로 다른 행을 집어가게 할 때 특히 유용하다.

---

### 3. 방법 2: 낙관적 락

잠그지 않는다. 대신 "내가 읽었을 때와 같은 상태면 쓰고, 아니면 실패"로 쓴다. 버전 컬럼을 두고 UPDATE의 WHERE에 넣는다.

```java
@Entity
public class Product {
    @Id @GeneratedValue
    private Long id;
    private int stock;

    @Version
    private Long version;
}
```

JPA가 `@Version` 필드를 보고 UPDATE를 이렇게 만든다.

```sql
UPDATE product SET stock = 0, version = 6 WHERE id = 1 AND version = 5;
```

A가 version 5를 읽고 UPDATE하면 1행이 바뀌고 version은 6이 된다. B도 5를 읽었는데 UPDATE를 날리면 `version = 5`인 행이 없어서 0행이 바뀐다. JPA는 이걸 보고 `OptimisticLockException`을 던진다(Spring에서는 `ObjectOptimisticLockingFailureException`으로 감싸진다). B는 실패했고, 재고는 0으로 정확하다.

락을 안 잡으니 대기가 없고 데드락도 없다. 읽기가 많고 충돌이 드문 곳에 맞다. 상품 정보 수정, 게시글 편집, 설정 변경처럼 "가끔 겹치는" 작업이다.

단점은 실패를 애플리케이션이 처리해야 한다는 것이다. 사용자 작업이면 "다른 사람이 먼저 수정했습니다. 다시 확인해주세요"를 보여주면 된다. 자동 처리라면 다시 읽어서 재시도한다.

```java
@Retryable(retryFor = ObjectOptimisticLockingFailureException.class,
           maxAttempts = 3, backoff = @Backoff(delay = 50))
@Transactional
public void order(Long productId) { ... }
```

재시도는 트랜잭션 바깥에서 해야 한다. `@Retryable`을 `@Transactional`과 같은 메서드에 붙이면 Spring이 프록시 순서를 맞춰주지만, 직접 루프를 돌 거면 트랜잭션 메서드를 바깥에서 호출하는 구조로 만든다. 트랜잭션 안에서 예외가 나면 그 트랜잭션은 이미 롤백 전용이라 같은 트랜잭션으로는 재시도가 안 된다.

충돌이 잦은 곳에 낙관적 락을 쓰면 재시도가 반복되면서 비관적 락보다 느려진다. 인기 상품 재고처럼 초당 수십 건이 한 행에 몰리면 낙관적 락은 맞지 않는다.

---

### 4. 방법 3: 원자적 UPDATE

읽고 계산해서 쓰는 대신, 계산을 DB에 맡긴다.

```sql
UPDATE product SET stock = stock - 1 WHERE id = 1 AND stock >= 1;
```

이 한 문장은 InnoDB가 행 락을 잡고 실행하므로 동시에 들어와도 순서대로 처리된다. `stock >= 1` 조건 덕에 재고가 0이면 0행이 바뀐다. 애플리케이션은 영향받은 행 수를 보고 성공인지 실패인지 안다.

```java
@Modifying
@Query("UPDATE Product p SET p.stock = p.stock - 1 WHERE p.id = :id AND p.stock >= 1")
int decreaseStock(@Param("id") Long id);
```

```java
if (productRepository.decreaseStock(productId) == 0) {
    throw new IllegalStateException("재고 없음");
}
```

읽기 쿼리가 없으니 lost update 자체가 생길 수 없다. 락 구간은 UPDATE 한 문장이라 가장 짧다. 재시도도 없다. 재고 차감, 포인트 사용, 조회수 증가, 잔액 변경처럼 "숫자를 더하거나 빼는" 작업에는 이게 가장 좋다.

한계는 "계산이 SQL로 표현되는 경우"에만 쓸 수 있다는 것이다. 차감 후 재고가 특정 값 이하면 알림을 보낸다거나, 여러 테이블의 값을 조합해 판단해야 하면 SQL 한 문장으로 안 된다. 그런 경우 비관적 락으로 돌아간다.

JPA를 쓸 때 주의할 점 하나. `@Modifying` 쿼리는 영속성 컨텍스트를 거치지 않고 DB에 바로 나간다. 같은 트랜잭션에서 이미 조회해둔 `Product` 엔티티가 있으면 그 객체의 `stock`은 옛 값이다. `@Modifying(clearAutomatically = true)`를 붙이거나, 이 UPDATE 뒤에는 엔티티를 다시 조회한다.

---

### 5. 어떤 걸 쓸까

| 상황 | 방법 |
|------|------|
| 숫자 증감 (재고, 포인트, 잔액, 카운트) | 원자적 UPDATE |
| 충돌 드묾, 읽기 위주 (게시글·설정 수정) | 낙관적 락 + 사용자에게 알림 |
| 충돌 잦음, 실패 불가, 로직 복잡 (결제, 정산) | 비관적 락, 구간 짧게, 잠금 순서 고정 |
| 작업 큐에서 여러 워커가 행 집어가기 | `FOR UPDATE SKIP LOCKED` |

실무에서는 섞어 쓴다. 재고는 원자적 UPDATE로 빼고, 주문 엔티티 자체의 상태 변경은 낙관적 락으로 보호하고, 정산 배치는 비관적 락으로 잠그는 식이다. 한 프로젝트에 한 방법만 쓸 이유는 없다.

---

### 6. DB 밖의 락

서버가 여러 대라도 위 세 방법은 전부 동작한다. 락이 DB에 걸리기 때문이다. 그래서 "분산 환경이니까 Redis 분산 락이 필요하다"는 생각은 대부분 틀렸다. 같은 DB의 같은 행을 보호하는 거라면 DB 락이 가장 정확하고 가장 싸다.

Redis 같은 외부 락이 필요한 경우는 보호할 대상이 DB 행이 아닐 때다. 외부 API를 한 번만 호출해야 한다거나, 파일을 한 프로세스만 만져야 한다거나, 여러 DB에 걸친 작업을 직렬화해야 할 때. 그마저도 락의 만료 시간, 락을 잡은 채 죽은 프로세스, 락 해제 전 트랜잭션 커밋 순서 같은 문제가 따라오니, DB 락으로 되는 일에는 쓰지 않는다.

---

### 정리

트랜잭션은 "내 작업이 통째로 되거나 안 되거나"를 보장하지, "내가 읽은 값이 쓸 때까지 그대로"를 보장하지 않는다. 그 간격을 메우는 게 락이다. 숫자 증감은 UPDATE 한 문장에 계산을 맡기고, 드문 충돌은 버전 컬럼으로 잡고, 잦은 충돌은 `FOR UPDATE`로 잠그되 구간을 짧게 둔다. 그리고 로컬에서 요청 하나씩 테스트할 때는 절대 안 보이는 문제니, 동시 요청을 쏘는 테스트를 하나는 만들어둔다. 스레드 100개로 같은 상품을 주문하게 하고 재고가 정확히 0에서 멈추는지 보는 테스트 하나면 충분하다.
