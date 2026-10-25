# Installation

Add the repository, then add only the modules you use. Each is a separate artifact under the
`br.com.finalcraft.everylibs` group at version **1.3.0**.

**Gradle**

```groovy
repositories {
    mavenCentral()
    maven { url = 'https://maven.petrus.dev/public' }
}

dependencies {
    implementation 'br.com.finalcraft.everylibs:everylibs-reflection:1.3.0'
    // implementation 'br.com.finalcraft.everylibs:everylibs-utils:1.3.0'
    // implementation 'br.com.finalcraft.everylibs:everylibs-executors:1.3.0'
}
```

**Maven**

```xml
<repositories>
  <repository>
    <id>petrus-public</id>
    <url>https://maven.petrus.dev/public</url>
  </repository>
</repositories>

<dependency>
  <groupId>br.com.finalcraft.everylibs</groupId>
  <artifactId>everylibs-reflection</artifactId>
  <version>1.3.0</version>
</dependency>
```

## Which artifact?

| You want… | Add |
|---|---|
| Reflection helpers (`FCReflectionUtil`) | `everylibs-reflection` |
| Shared primitives (`Tuple`, `MinMax`, …) | `everylibs-common` |
| Collection / time / file / math helpers | `everylibs-utils` |
| Virtual-thread-aware executors | `everylibs-executors` |

`everylibs-utils` and `everylibs-executors` expose `everylibs-common` via `api`, so it arrives
transitively. `everylibs-reflection` is a **leaf** — depend on it on its own.

> 📌 **Note** — `everylibs-reflection` no longer pulls in `everylibs-common`. If you used to rely on
> getting `common` transitively through `reflection`, declare `everylibs-common` directly.

## Java requirements

The published artifacts are **Java 8 bytecode**, so everything runs on **Java 8+**. Features from
newer JVMs (e.g. Java 21 virtual threads in `executors`) are reached through guarded runtime
reflection, so the Java 8 floor always holds.

## See also

- **[[Reflection]]** — the main module's API and examples.
