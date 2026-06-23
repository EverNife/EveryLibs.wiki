# EveryLibs

### Small, modular Java libraries. One repository. Add only what you need.

A set of independently-published utility libraries for the JVM. Each module is a separate Maven
artifact, so you pull in only the piece you want — there is no monolith. Every module is **written
in Java 17 syntax and compiled to Java 8 bytecode** (via [Jabel](https://github.com/bsideup/jabel)),
so it runs anywhere Java 8+ does.

EveryLibs is extracted from, and used by,
[EverNifeCore](https://github.com/EverNife/EverNifeCore) — its general-purpose pieces, carved out
as small standalone artifacts.

This wiki is the **developer guide**.

---

## Start here

1. **[[Installation]]** — add the repository and the one module you need.
2. **[[Reflection]]** — the flagship: a clean, fast, cached reflection toolkit.

## Modules

| Module | Artifact | Depends on | What it gives you |
|---|---|---|---|
| **[[Reflection]]** | `everylibs-reflection` | — | `FCReflectionUtil` — a tree over `MethodHandle`-backed, cached field/method/constructor/class/annotation lookups. |
| **[[Common]]** | `everylibs-common` | — | Shared primitives: `Tuple`, `Triple`, `MinMax`, `SimpleEntry`, `MergeListResult`, `TriState`, and `FCJavaVersion`. |
| **[[Utils]]** | `everylibs-utils` | `common` | Everyday helpers: `FCCollectionsUtil`, `FCTimeUtil`, `FCFileUtil`, `FCMathUtil`, `FCInputReader`, `NumberWrapper`. |
| **[[Executors]]** | `everylibs-executors` | `common`, `reflection` | `FCExecutorsUtil` and a virtual-thread-aware scheduled executor (Java 21 virtual threads when available, a bounded pool otherwise). |

`reflection` is a leaf (pure `java.lang.reflect` + `java.lang.invoke`). The others build on `common`.

> 📌 **Note** — this wiki lives in its own git repository, cloned into `wiki/` inside the main
> project and ignored by it. To edit, see [[Editing this Wiki]].
