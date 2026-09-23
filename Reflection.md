# Reflection

`everylibs-reflection` is a small, fast reflection toolkit. One entry point — `FCReflectionUtil` —
exposes a tree of lookups for fields, methods, constructors, classes and annotations. Every lookup
is **`MethodHandle`-backed and cached**, and **returns the resolved handle or `null`** — a "not
found" is never an exception.

> 📌 **Note** — only a *real* failure throws `ReflectionException`: access denied, the invoked
> target threw, or misuse (wrong argument count, wrong value type, a static-only call on an instance
> member). A miss is just `null`.

> 🧩 **IDE support** — an IntelliJ IDEA plugin completes, navigates and renames the **member-name
> and class-name strings** in these calls (the way the IDE already does for
> `Class.getDeclaredField("…")`), so `getField(Player.class, "na…")` offers `name`, `nameTag`, …
> It ships separately as [everylibs-idea-plugin](https://github.com/EverNife/everylibs-idea-plugin).

---

## The entry point

```java
FCReflectionUtil.getMethods()      // method lookups
FCReflectionUtil.getFields()       // field lookups
FCReflectionUtil.getConstructors() // constructor lookups
FCReflectionUtil.getClasses()      // class-name resolution
FCReflectionUtil.getAnnotations()  // annotation lookup & scanning
FCReflectionUtil.of(SomeClass.class) // a fluent handle bound to one class
FCReflectionUtil.clearCache()   // drop cached lookups (e.g. on plugin reload)
```

## Methods

```java
MethodInvoker<String> greet = FCReflectionUtil.getMethods().getMethod(Greeter.class, "greet", String.class);
if (greet != null) {
    String out = greet.invoke(instance, "world");   // instance call
}

// static method: skip the null target
MethodInvoker<?> create = FCReflectionUtil.getMethods().getMethod(Factory.class, "create");
Object made = create.invokeStatic();
```

Parameter matching is primitive/wrapper aware: an exact match wins, but `setHealth(double)` is also
reachable with a `Double.class` token when no exact match exists.

## Fields

```java
FieldAccessor<String> name = FCReflectionUtil.getFields().getField(Player.class, "name", String.class);
String current = name.get(player);
name.set(player, "Steve");

// static field: no target needed
FieldAccessor<Integer> max = FCReflectionUtil.getFields().getField(Config.class, "MAX", int.class);
int value = max.get();
max.set(20);
```

## Constructors

```java
ConstructorInvoker<Widget> ctor = FCReflectionUtil.getConstructors().getConstructor(Widget.class, int.class);
Widget w = ctor.newInstance(7);
```

## Classes (and NMS-style probing)

```java
Class<?> entity = FCReflectionUtil.getClasses().getClass("net.minecraft.world.entity.Entity"); // or null

// Probe several version-specific names; take the first that exists on this server:
Class<?> player = FCReflectionUtil.getClasses().getFirstClass(
        getClass().getClassLoader(),
        "net.minecraft.world.entity.player.Player", // 1.17+
        "net.minecraft.server.v1_16_R3.EntityHuman" // legacy
);
```

> 💡 **Tip** — `getClass(name, loader)` resolves through a specific classloader **without**
> initializing the class (no `<clinit>`), which is what you want when probing NMS/OBC types.

`getClass` answers `null` both for a class that is not there and for one that is there but cannot
link or initialize. When the difference matters - a hybrid server that carries a type and fails to
load it should be reported, not treated as "not this platform" - ask `lookupClass` instead:

```java
ClassLookup bus = FCReflectionUtil.getClasses().lookupClass("net.minecraftforge.eventbus.api.IEventBus");
if (bus.isUnlinkable()) {
    throw new IllegalStateException(bus.getName() + " is on this server but cannot be loaded", bus.getLinkageError());
}
boolean modern = bus.isFound() && bus.getType().isInstance(candidate); // isAbsent(): a normal platform difference
```

`lookupClass(name, loader)` is the same question through a specific loader, without `<clinit>`.

## Annotations

```java
// Walks superclasses AND interfaces:
MyAnn ann = FCReflectionUtil.getAnnotations().getAnnotationDeeply(SomeType.class, MyAnn.class);

// "Which methods carry @EventHandler?"
List<MethodInvoker<?>> handlers =
        FCReflectionUtil.getAnnotations().methodsAnnotatedWith(listener.getClass(), EventHandler.class);
```

## Fluent handle (`ClassReflect`)

When you do several lookups on the same class, bind it once:

```java
ClassReflect<Widget> r = FCReflectionUtil.of(Widget.class);
Widget w = r.constructor(int.class).newInstance(7);      // ConstructorInvoker<Widget>, no cast
String label = r.typedMethod("label", String.class).invoke(w);
```

## Walking fields lazily

`fieldWalker` builds an accessor only when you ask for the next one, so you can stop early without
wrapping every field. The boolean decides whether it descends into superclasses.

```java
Iterator<FieldAccessor<?>> it = FCReflectionUtil.getFields().fieldWalker(Entity.class, /*includeInherited*/ true);
while (it.hasNext()) {
    FieldAccessor<?> f = it.next();
    if (f.getField().getType() == UUID.class) { /* found it */ break; }
}
```

---

## Good to know

- **Cached & released automatically.** Resolved handles are cached per owner class; the cache is
  released when that class's classloader unloads. On a hot-reload, call
  `FCReflectionUtil.clearCache()` as an explicit reset.
- **`@Nullable` everywhere it matters** — lookups are annotated, so an IDE flags a missing null check.
- The lookups are also reachable directly via their singletons (`MethodReflection.INSTANCE`, …);
  `FCReflectionUtil` just returns those.

## See also

- **[[Installation]]** — add `everylibs-reflection` to your build.
