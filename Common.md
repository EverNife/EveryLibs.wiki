# Common

`everylibs-common` — small, dependency-free building blocks shared by the other modules. No
framework, no magic; just typed primitives you reach for constantly.

```groovy
implementation 'br.com.finalcraft.everylibs:everylibs-common:1.0.0'
```

## Primitives

| Type | What it is |
|---|---|
| `Tuple<L, R>` | A pair. `Tuple.of(left, right)`. |
| `Triple<L, M, R>` | A triple. `Triple.of(left, middle, right)`. |
| `MinMax<T>` | A `min`/`max` range. `MinMax.of(min, max)`. |
| `SimpleEntry<K, V>` | An immutable `Map.Entry`. `SimpleEntry.of(key, value)`. |
| `MergeListResult<E>` | The result of a list merge — `getUpdated()`, `getRemoved()`, `getAdded()` (produced by `FCCollectionsUtil.mergeListWithDTO`). |

## `TriState`

A three-valued boolean — `TRUE`, `FALSE`, or `UNKNOWN` — for when "not set" is distinct from "false".

```java
TriState state = TriState.of(someNullableBoolean); // null -> UNKNOWN
if (state.isKnown()) {
    boolean value = state.isTrue();
}
```

`isSet()` / `isKnown()`, `isTrue()` / `isFalse()` / `isUnknown()`, `toBoolean()` (null when unknown).

## `FCJavaVersion`

Detect and compare the running Java major version without parsing system properties yourself.

```java
if (FCJavaVersion.isHigherEquals(FCJavaVersion.JAVA_21)) {
    // safe to use Java 21+ features (via reflection — the bytecode floor is Java 8)
}
FCJavaVersion current = FCJavaVersion.getCurrent();
```

`isHigher` / `isHigherEquals` / `isLower` / `isLowerEquals` / `isEqual` all compare the current
runtime against the version you pass.

## See also

- **[[Reflection]]** · **[[Utils]]** · **[[Executors]]** — the modules that build on these.
