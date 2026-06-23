# Executors

`everylibs-executors` — thread-pool and scheduling helpers that use Java 21 **virtual threads**
when the runtime supports them, and fall back gracefully otherwise. Virtual threads are reached
through reflection guarded by `FCJavaVersion`, so the artifact stays Java 8 compatible.

```groovy
implementation 'br.com.finalcraft.everylibs:everylibs-executors:1.0.0'
```

## `FCExecutorsUtil`

```java
// A virtual-thread-per-task executor on Java 21+, a bounded thread pool on older runtimes:
ExecutorService pool = FCExecutorsUtil.createVirtualExecutorIfPossible("MyPlugin");

// Thread counts clamped to the machine's core count:
MinMax<Integer> threads = FCExecutorsUtil.getMinMaxThreadCountBoundedToSystemCoreCount(2, 8);
```

## `VirtualThreadedScheduledExecutor`

A `ScheduledExecutorService`-style scheduler backed by virtual threads when available — schedule
one-shot and recurring tasks without tying up platform threads.

```java
VirtualThreadedScheduledExecutor scheduler = new VirtualThreadedScheduledExecutor("MyPlugin");
scheduler.schedule(task, 5, TimeUnit.SECONDS);
scheduler.scheduleAtFixedRate(tick, 0, 1, TimeUnit.SECONDS);
scheduler.shutdown();
```

`execute`, `schedule`, `scheduleAtFixedRate`, `shutdown` / `shutdownNow`, `awaitTermination`,
`isShutdown` / `isTerminated`, and `close()` (try-with-resources).

## `SimpleThreadFactory`

A small `ThreadFactory` that names and configures (daemon, etc.) the threads it creates — handy when
building your own pools.

## See also

- **[[Common]]** — `FCJavaVersion` (the runtime-version guard) and `MinMax`.
