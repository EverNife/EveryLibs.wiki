# Utils

`everylibs-utils` — everyday helpers for collections, time, numbers, parsing and files. All static
(except the fluent `NumberWrapper`).

```groovy
implementation 'br.com.finalcraft.everylibs:everylibs-utils:1.0.0'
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
- **`NumberWrapper<N>`** — a fluent, type-preserving wrapper for arithmetic and clamping on any
  `Number`:

```java
int clamped = NumberWrapper.of(value).bound(0, 100).increment(5).intValue();
```

## See also

- **[[Common]]** — the primitives `utils` returns (e.g. `MergeListResult`).
