# Utils

`everylibs-utils` — everyday helpers for collections, time, numbers, parsing and files. All static
(except the fluent `NumberWrapper` and the `Balance` holder).

```groovy
implementation 'br.com.finalcraft.everylibs:everylibs-utils:1.3.0'
```

## `FCCollectionsUtil`

```java
List<T> reversed = FCCollectionsUtil.reversed(list);            // reverse in place, return it
List<List<T>> parts = FCCollectionsUtil.partitionEvenly(list, 4); // split evenly into N sublists

// Sync an entity list against a DTO list (add new, update matched, remove missing), in place:
MergeListResult<User> result = FCCollectionsUtil.mergeListWithDTO(
        users, dtos,
        User::getId, UserDTO::getId,
        (dto, user) -> user.setName(dto.getName()),   // update an existing entity
        dto -> new User(dto.getName()));              // build a new one
// result.getAdded() / getRemoved() / getUpdated()
```

## `FCInputReader`

Null-safe parsing of strings into numbers, `UUID`, `Boolean`, or enums — each with an optional
default instead of throwing.

```java
int port = FCInputReader.parseInt(text, 25565);          // default on bad input
UUID id  = FCInputReader.parseUUID(text);                // null on bad input
Mode m   = FCInputReader.parseEnum(Mode.class, text, Mode.SURVIVAL);
```

Covers `parseInt/Long/Short/Byte/Double/Float/BigInteger/BigDecimal/Boolean/UUID/Enum`.

## `FCTimeUtil`

```java
String pretty = FCTimeUtil.fromMillis(90_000);          // human-readable duration
Long millis   = FCTimeUtil.toMillis("1h30m");           // parse back to millis
String when   = FCTimeUtil.getFormatted(epochMillis, formatter);
```

## `FCMathUtil`, `FCFileUtil`, `NumberWrapper`

- **`FCMathUtil`** — `getMedian(list)`, `normalizeDouble(value[, decimals])`, a shared `getRandom()`.
- **`FCFileUtil`** — small file helpers such as `isEmpty(folder)`.
- **`NumberWrapper<N>`** — a fluent, type-preserving wrapper for arithmetic and clamping on an
  `Integer`, `Long`, `Float`, `Double`, `Byte` or `BigDecimal`. It is mutable and not thread-safe:
  for a value shared across threads use `Balance` (below).

```java
int clamped = NumberWrapper.of(value).bound(0, 100).increment(5).intValue();

// BigDecimal is exact: divide uses MathContext.DECIMAL128 (1/3 does not throw),
// two BigDecimal wrappers equal by value (1.00 == 1), toString is plain ("100.00").
BigDecimal price = NumberWrapper.of(new BigDecimal("19.90")).multiply(new BigDecimal("3")).normalize().get(); // 59.70
```

## NumericSpec and Balance

`NumericSpec` is the numeric rule of a domain: the scale every value is rounded to, the
`RoundingMode` that decides ties, and an optional floor and ceiling (both clamp, they never refuse).
It is immutable. `round` only rounds, `clamp` only applies the bounds, `apply` is `clamp(round(x))`.

```java
NumericSpec.MONEY;   // 2 decimals, HALF_UP, no floor (a wallet may carry an audited debt)
NumericSpec.POINTS;  // 2 decimals, HALF_UP, floor 0
NumericSpec tickets = NumericSpec.of(0, RoundingMode.DOWN).withFloor(BigDecimal.ZERO).withCeiling(new BigDecimal("64"));
```

`Balance` is a `BigDecimal` holder that applies its `NumericSpec` to every change and debits by
compare-and-set. The stored value is always `spec.apply(value)`; `get()`/`set(BigDecimal)` are the
access pair and `toString()` is the plain decimal, so a stored number like `"money": 123.45` loads
with `balance.set(new BigDecimal("123.45"))`.

```java
Balance wallet = Balance.of(NumericSpec.MONEY, new BigDecimal("100"));
wallet.give(new BigDecimal("12.345"));   // 112.35
wallet.has(new BigDecimal("50"));        // a hint only: another thread may take first
```

`tryTake(amount)` is the only way to debit safely: it succeeds only if the whole amount can leave
without going below zero or outside the spec, and changes nothing otherwise.

```java
// a purchase - no hasMoney + removeMoney window for a second thread to slip through
if (!wallet.tryTake(price)) {
    player.sendMessage("Not enough money.");
    return;
}
deliver(player, item);
```

Thread: every `Balance` operation is lock-free and safe from any thread; `give`, `tryTake` and
`update` retry on a lost race, so an operator passed to `update` must be pure. A `Balance` is a live
holder: `equals` is identity, compare `get()` values instead.

## See also

- **[[Common]]** — the primitives `utils` returns (e.g. `MergeListResult`).
