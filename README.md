# JavaOOP

# CorePay — Progressive Java OOP & JVM Study Guide

A curated set of **12 self-contained, single-file Java exercises** built around a single payment-processing domain (`CorePay`). Each exercise stacks core Object-Oriented Programming concepts, modern Java features, JVM runtime behaviors, and classic design patterns into compact, runnable programs — paired with the expected output directly beneath the code.

All exercises live in `corepay_exercises.txt` and require **zero external libraries or build tools**.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `corepay_exercises.txt` | All 12 progressive `CorePayApp.java` exercises with expected console output under each snippet. |
| `README.md` | Project overview, concept map, study workflow, and run instructions. |

---

## Exercise Roadmap

Each exercise targets a specific layer of Java OOP and runtime semantics:

| # | Focus Area | Key Concepts Covered |
| :-: | :--- | :--- |
| 01 | **Memory, Overloading & References** | Method overloading vs. varargs resolution, pass-by-value semantics, reference aliasing, `null`, island of isolation. |
| 02 | **Constructors & Lifecycle Mechanics** | Static import, `static` vs. instance vs. local variables, blank `final`, `this(...)` chaining, copy constructor, `private` constructor with static factory method. |
| 03 | **Initialization Order & Traps** | `abstract` classes, compile-time constants, `static` and instance initializer blocks, constructor execution order, calling overridable methods from a superclass constructor, `instanceof` pattern matching. |
| 04 | **Access Control & Immutability** | All four access modifiers (`private`, package-private, `protected`, `public`), encapsulation with validation, immutable class design, defensive copying for mutable fields (`Date`). |
| 05 | **Inheritance, Hiding & Dispatch** | Composition (`HAS-A`) vs. inheritance (`IS-A`), field hiding, `static` method hiding vs. overriding, covariant return types, upcasting, safe downcasting. |
| 06 | **Modern Interfaces & Sealed Types** | Marker interface, `@FunctionalInterface` + lambda, interface `default` / `static` / `private` methods, diamond conflict resolution (`Interface.super`), `sealed` interfaces, exhaustive pattern-matching `switch`. |
| 07 | **Nested Classes & Functional Style** | Static nested, member inner, local inner, and anonymous classes, effectively final capture, `this` binding (anonymous class vs. lambda), method references, Streams. |
| 08 | **Enums, Records & Generics** | Constant-specific enum behavior, `EnumMap`, `record` with compact constructor validation/normalization, bounded generics (`<T extends Number>`), PECS wildcards (`? extends` / `? super`). |
| 09 | **`Object` Contracts & Sorting** | `equals`, `hashCode`, `toString`, `getClass`, `HashSet` deduplication, `Cloneable` deep copy, `Comparable` natural ordering, chained `Comparator`. |
| 10 | **Exceptions, Relationships & Resources** | Custom checked exceptions, Composition vs. Aggregation vs. Dependency, `AutoCloseable`, `try-with-resources` execution order (`close()` vs. `catch` / `finally`). |
| 11 | **Concurrency Keywords & Patterns** | `Serializable`, `transient`, `volatile`, `synchronized`, double-checked locking Singleton, Strategy + Open/Closed Principle, Constructor Dependency Injection, Decorator pattern. |
| 12 | **Metadata, Reflection & JVM Internals** | Custom `@Retention(RUNTIME)` annotation, private field injection via Reflection, ClassLoader hierarchy, `WeakReference` and GC hints. |

---

## How to Study From This Repository

These exercises are designed for **active recall and mental execution**, not passive reading. Follow this loop for each exercise:

1. **Read the code without looking at the output.** Stop right before the console output block beneath each exercise.
2. **Trace execution on paper (or in your head).** Pay special attention to compile-time types vs. runtime types, variable scope, initialization order, and reference vs. value copying.
3. **Write down your exact predicted output** before running anything.
4. **Copy the snippet into `CorePayApp.java`, compile, and run it.**
5. **Compare your prediction with the actual output.** Whenever they differ, identify the exact Java language or JVM rule behind the surprise (e.g., why field access uses the reference type while overridden methods dispatch dynamically).
6. **Mutate one line to test your understanding.** Examples: change a field from `static final` to `static`, remove a defensive copy, swap `? super` with `? extends`, or remove a `hashCode()` override — and predict what breaks or changes.

> **Tip:** Once you finish all 12 exercises, apply the concepts directly inside a multi-file project rather than repeating similar drills.

---

## How to Run an Exercise

### Prerequisites
- **JDK 21+** recommended (runs all 12 exercises directly with zero extra flags).
- **JDK 17** works for Exercises 01–05 and 07–12 directly; Exercise 06 uses pattern matching in `switch`, which is a preview feature in Java 17.

### Running Any Snippet
1. Copy one exercise block from `corepay_exercises.txt` into a file named `CorePayApp.java`.
2. Compile and execute:

```bash
javac CorePayApp.java
java CorePayApp
