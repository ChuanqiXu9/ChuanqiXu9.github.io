---
layout: post
title: "A Query-Based Compilation Model for C++ to Avoid Unnecessary Recompilations"
date: 2026-12-29 +0800
categories: C++
toc: true
mermaid: true
math: true
---

* TOC
{:toc}

## Abstract

The traditional C/C++ compilation model contains many redundant recompilations.

The appearance of C++20 modules erases the duplicated compilation/parsing for headers in a single build process.
However, it doesn't eliminate unnecessary recompilations across different build processes.

To address this issue, we designed a new query-based compilation model that tracks dependencies precisely and
recompiles files only when necessary. We implement this downstream. To evaluate the effectiveness of our
approach, we test it in a real-world project with a codebase of ~7 million LoC of C/C++ (in a polyglot monorepo of ~15 million lines), and we use 200 consecutive real commits to mimic the impact in the real world with build cache enabled.

The test results show that:
- In end-to-end stats, the number of C++ compilation tasks reduces 64.0% and the critical-path time of C++ compilation reduces 61.7%.
- If we ignore the cases excluded by the query mechanism by design (see the following chapter for the definition), the
number of C++ compilation tasks (including linking) reduces 89.2% and the critical-path time of C++ compilation (including linking) reduces 84.6%.

## Quick Example

```C++
// M.cppm
export module M;
export int foo() { return 1; }
export int bar() { return 2; }
export int baz() { return 3; }
```

```C++
// a.cpp
import M;
int use_a() { return foo(); }
```

```C++
// b.cpp
import M;
int use_b() { return bar(); }
```

Previously, if we modify the implementation for `baz()` or add another new function in `M`, both `a.cpp` and `b.cpp` may be recompiled.

With our new approach, neither `a.cpp` nor `b.cpp` would be recompiled no matter if `baz()` is changed or new unrelated functions are added to `M`, or even if the implementation of `foo()` or `bar()` is modified, as long as their corresponding interface remains the same.

That means, if we remove `foo()` from `M`, we still don't have to recompile `b.cpp`.

## Motivation

It is common that, in real development, upstream modules (here, a logical module that can be a header in practice) have many components, and many downstream modules
depend on the specific components they actually use, rather than the entire module. However, in the current C/C++
compilation model, once the upstream module changes, all the downstream modules will be rebuilt regardless of
whether the changed components may affect them.

```mermaid
flowchart TD
    M["Upstream Module M: only function g changed"]:::changed

    M --> A["TU A · does not use g<br/>Recompiled"]:::changed
    M --> B["TU B · does not use g<br/>Recompiled"]:::changed
    M --> C["TU C · does not use g<br/>Recompiled"]:::changed
    M --> D["TU D · does not use g<br/>Recompiled"]:::changed
    M --> E["TU E · uses g<br/>Recompiled"]:::changed

    A --> A1["Output unchanged"]:::unchanged
    B --> B1["Output unchanged"]:::unchanged
    C --> C1["Output unchanged"]:::unchanged
    D --> D1["Output unchanged"]:::unchanged
    E --> E1["Output changed"]:::updated

    classDef changed fill:#fdf2f2,stroke:#b91c1c,color:#991b1b,font-weight:bold
    classDef unchanged fill:#fefce8,stroke:#a16207,color:#854d0e,font-weight:bold
    classDef updated fill:#eff6ff,stroke:#1d4ed8,color:#1e40af,font-weight:bold
    linkStyle 0,1,2,3,4 stroke:#b91c1c,stroke-width:2px
```

Obviously, this is a big waste. We hope to introduce a mechanism to solve the issue. So that we can have

```mermaid
flowchart TD
    M["Upstream Module M: only function g changed"]:::changed

    M --> A["TU A · does not use g<br/>Dep hash unchanged"]:::reused
    M --> B["TU B · does not use g<br/>Dep hash unchanged"]:::reused
    M --> C["TU C · does not use g<br/>Dep hash unchanged"]:::reused
    M --> D["TU D · does not use g<br/>Dep hash unchanged"]:::reused
    M --> E["TU E · uses g<br/>Dep hash changed"]:::changed

    A --> A1["Reuse cached object"]:::reused
    B --> B1["Reuse cached object"]:::reused
    C --> C1["Reuse cached object"]:::reused
    D --> D1["Reuse cached object"]:::reused
    E --> E1["Recompile"]:::changed

    classDef changed fill:#fdf2f2,stroke:#b91c1c,color:#991b1b,font-weight:bold
    classDef reused fill:#ecfdf5,stroke:#047857,color:#065f46,font-weight:bold
    linkStyle 0,1,2,3 stroke:#047857,stroke-width:2px
    linkStyle 4 stroke:#b91c1c,stroke-width:2px
    linkStyle 5,6,7,8 stroke:#047857,stroke-width:1.5px
    linkStyle 9 stroke:#b91c1c,stroke-width:1.5px
```

## High Level Design

In this section, we will introduce the design and implementation of the query-based compilation model at a high level. We call this mechanism "Rebuild Query".

The high-level idea is to make the compiler compute the hash of each entity in each TU to represent its semantic equivalence. The build system will then store these hash values for different entities. When the build system needs to recompile, it will query the compiler to determine whether the cached object can be reused or recompilation is necessary.

```mermaid
flowchart TD
    subgraph B1["Initial Build (Cold / Cache Miss)"]
        direction LR
        Src1["TU Source (.cpp / .cppm)<br/>+ Upstream BMIs (.pcm)"] --> C1["Compiler"]
        C1 --> Out1["Cached Outputs<br/>(.o / .pcm)"]
        C1 --> Snap1["tu-snapshot<br/>(Entity Dep Hashes)"]
    end

    subgraph B2["Incremental Build (Upstream BMI Changed)"]
        direction TB
        Up["New Upstream BMI (.pcm)"] --> BS["Build System"]
        Snap1 -.->|"cached snapshot"| BS
        BS -->|"Rebuild Query<br/>(tu-snapshot + new BMIs)"| Q["Compiler Query"]
        Q --> Dec{"Any used dep hash<br/>changed?"}
        Dec -->|"No (needsRebuild = false)"| Reuse["Reuse Cached .o / .pcm"]:::reused
        Dec -->|"Yes (needsRebuild = true)"| Recomp["Recompile TU &<br/>Update Cache / Snapshot"]:::changed
        Out1 -.->|"cache reuse"| Reuse
    end

    classDef changed fill:#fdf2f2,stroke:#b91c1c,color:#991b1b,font-weight:bold
    classDef reused fill:#ecfdf5,stroke:#047857,color:#065f46,font-weight:bold
    linkStyle 6 stroke:#047857,stroke-width:2px
    linkStyle 7 stroke:#b91c1c,stroke-width:2px
```

### Headers or C++20 Named Modules?

In our experiments, we only do this for C++20 named modules. But, technically, this is not only for C++20 named modules.
We can do this for headers too.
But the property of C++20 named modules gives us a way to isolate compilation naturally.

But if we want to make this for headers, we need to isolate the compilation for headers and we need to
carefully compute the identity hash for each entity in the headers. That is conceptually the same thing
with header units, or explicit clang headers.

It is technically possible to do header units, but we haven't covered it in our experiments.

In the following sections, we will cover only C++20 named modules.

## Implementation Design

### Clang Serialization

People who are familiar with the current C++20 modules serialization details in clang will recognize this as impossible.

The current module serialization model fundamentally disallows such behavior because it is unsafe. Currently, Clang serialization references other entities by indexing.

For example,

```C++
// M.cppm
export module M;
export int foo() { return 1; }
export int bar() { return 2; }
export int baz() { return 3; }
```

We may assign index `1` for the entity `foo()` and the index `2` for the entity `bar()`.

Then in the consumer side:

```C++
// b.cppm
export module B;
import M;
export inline int use_b() { return bar(); }
```

Then Clang assigns the index `1` to the dependency on module `M`. The reference to `bar()`
will be stored as `(1, 2)` in the BMI for the module `B`.

That is, when deserializing `use_b()` in module B, Clang looks up the second declaration in the first module dependency of module `B`. In the BMI of module `B`,
Clang records a table of dependent modules. We can therefore determine that the first module dependency of module `B`
is module `M` by looking only at the BMI of module `B`.

However, we cannot determine which entity the index `2` actually refers to in module `M`
without looking at the BMI of module `M`.

That means, it is fundamentally unsafe to use a new BMI of module `M` without also updating the BMI of
module `B` that depends on it.

So the idea we described earlier is fundamentally incompatible with the current clang modules serialization model.

To solve this, we need to convert the fragile index-based connection to a stable one. We also need to at least
preserve reader-side performance. Following the principle of Clang's serialization design, we can move more
work to the writer side while keeping the reader side as lightweight as possible.

Previously, the reference to an entity was a 64-bit integer: 32 bits for the module index and 32 bits for the entity index within the corresponding module.

```mermaid
flowchart LR
    subgraph ref["64-bit Entity Reference"]
        direction LR
        A["module index<br/>(32 bits)"] --- B["entity index<br/>(32 bits)"]
    end
```

Now we replace the reference with a special integer whose upper 32 bits are 0, whose highest bit in the lower 32 bits is 1, and whose remaining lower 31 bits store an index into the list of information in the same BMI.

```mermaid
flowchart TB
    subgraph ref["64-bit Entity Reference (DeclInfoID)"]
        direction LR
        Z["0<br/>(unused, 32 bits)"] --- F["1<br/>(flag, bit 31)"] --- I["entity info index<br/>(31 bits)"]
    end

    subgraph arr["Entity Info List (in BMI)"]
        direction LR
        E0["Entity Info [0]"] --- E1["Entity Info [idx]"] --- E2["..."] --- EN["Entity Info [N]"]
    end

    I --> E1
```

Entity Info is a structure that contains the identity hash and the declaration name of an entity. The identity hash
is used to look up the corresponding entity efficiently and globally. The declaration name is not necessary for the lookup but can be useful for debugging or informational purposes. For example, if we can't find a declaration using the identity hash, we can report what's missing. During debugging, we can also verify whether the finally deserialized declaration has the same name.

```mermaid
flowchart LR
    subgraph info["Entity Info"]
        direction LR
        H["Hash"] --- D["DeclarationName (Optional)"]
    end
```

Here the list of Entity Info is the collection of entities referenced in the current BMI.

For the entities in the BMI, we will create Entity Info for all of them. We then have a bidirectional map from the hash value to the index for all local entities.

During deserialization, the reader can translate the entity info index to the hash value and look up that hash value in all the maps to get the corresponding index. At runtime, the new mechanism therefore becomes the old mechanism. The design allows us to avoid more bugs and performance penalties.

```mermaid
flowchart TB
    subgraph BMI["Per-BMI Structures"]
        direction LR
        InfoList["Entity Info List<br/>entity info index -> (Hash, Optional Name)"]
        HashMap["Local Entity Map<br/>Hash -> Local Entity Index"]
    end

    subgraph Deser["Deserialization (Reader)"]
        direction TB
        NewRef["New Reference (DeclInfoID)<br/>(flag = 1 | entity info index)"]
        Step1["1. Translate entity info index to 64-bit Hash"]
        Step2["2. Lookup Hash in all Local Entity Maps"]
        OldRef["Runtime: GlobalDeclID<br/>(module index | local entity index)"]

        NewRef --> Step1 --> Step2 --> OldRef
    end

    InfoList -.-> Step1
    HashMap -.-> Step2
```

Here are some design choices:

- We use a 64-bit hash. A 32-bit hash is not allowed. The hash space of a 32-bit hash is roughly $2^{32} \approx 4.29 \times 10^9$. For 500,000 entities, the expected number of hash collisions is 29.1. The probability of at least one collision is almost 100%. This number of entities can easily be reached in real-world large projects. For a 64-bit hash, the expected number of collisions is $6.8 \times 10^{-9}$.
- We didn't record the module index in entity index or entity info. As we hope moving an entity from `M:partA` to `M:partB` won't cause redeclaration for the user of `M`. The semantic of module `M` is recorded in the hash value.
- The hash is computed once. The reader, which needs to record the hash value, doesn't need to recompute it; it can simply use the hash value from the bidirectional map by using the global index. We therefore leave the heavy work to the writer side.

By making this refactoring, now it is technically possible to replace the bottom BMI without changing the new BMI.

### Impact Hash

The above design introduces identity hash. But it is not enough to have identity hash only. To solve the problem, we introduced impact hash.

The identity hash solves the problem of determining whether two references are to the same entity. The impact hash determines whether a change to that entity will affect downstream users.

For example,

```C++
inline int foo() { return 1; }
```

and

```C++
inline int foo() { return 2; }
```

will have the same identity hash but different impact hash.

Another example may be more vivid:

```C++
export module M;
export struct Widget { int x; };
```

```C++
// B.cppm
export module B;
import M;
export void take(Widget *w);
```

Now we update module M as:

```C++
export module M;
export struct Widget { int x; int y; };
```

Then, without knowing any technical details, we can feel it is valid to not rebuild module B.

This case explains why we split the identity hash and impact hash. In module B, we don't need the impact hash for `Widget`.

A slightly more complete case:

```C++
export module M;
export struct Widget { void foo(); };
```

```C++
// B.cppm
export module B;
import M;
export void take(Widget *w) {
    w->foo();
}
```

Now we use a member of `Widget` in module B, and we record the dependency as `(Widget, foo)`. When the rebuild query runs, the compiler only needs to consider whether `(Widget, foo)` changes. If it doesn't, module B doesn't need to be rebuilt
even if we add more members to `Widget` which are not used in module B.

### Snapshot

To describe the dependency precisely, the compiler will emit a snapshot file for TU which imports a module.

```mermaid
flowchart LR
    Src[".cpp / .cppm"] --> Compiler["Compiler"]
    Compiler --> Obj[".o"]
    Compiler --> PCM[".pcm (for .cppm)"]
    Compiler --> Snap["tu-snapshot"]
```

In the snapshot file, we describe the dependencies of the translation unit and the imported module units.

We describe the dependency as a five-element tuple: `(ModuleUnit, Identity Hash, Impact Hash, Kind, Lookup Recipe)`.

Describing the dependency mechanism in detail and precisely is very hard. It may be easier to infer the details from
the source code itself.

I'll try to describe these concepts and some key design principles by examples.

#### Example 1: A Trivial Example to Show Our Intuition

```C++
// M.cppm
export module M;
export int foo(int x = 42);

// a.cpp
import M;
int g() { return foo(); }
```

Then we model the dependencies of `a.cpp` on `M.cppm` as two tuples:

```
{ kind: "function",         module_unit: "M", identity: hash(M::foo(int)),     impact: 0x1111,  lookup_recipe: null }
{ kind: "default_argument", module_unit: "M", identity: hash(M::foo, param#0), impact: 0x2222,  lookup_recipe: null }
```

Here the impact hash value of the default function includes the default argument value. So when the default argument changes, the impact hash will change accordingly. Then the compiler will tell the build system: rebuild it!

#### Example 2: Different Dependency Cases for Classes

```C++
// M.cppm
export module M;
export struct Widget {
  int x;
  void foo();
};

// a.cpp - pointer use only (observes type_category)
import M;
Widget *p = nullptr;

// b.cpp - memory layout only (observes class_layout)
import M;
int s = sizeof(Widget);

// c.cpp - pass by value, depends on calling convention & ABI (observes class_abi)
import M;
extern void sink(Widget w);
void call(Widget w) { sink(w); }

// d.cpp - type traits only (observes class_property)
import M;
static_assert(__is_aggregate(Widget));
static_assert(__is_trivially_copyable(Widget));

// e.cpp - calls a specific member function (observes type_category + member_lookup)
import M;
void use(Widget *w) { w->foo(); }
```

The corresponding dependencies are:

```C++
// a.cpp
{ kind: "type_category",  module_unit: "M", identity: hash(Widget),  impact: 0x1111 }

// b.cpp
{ kind: "class_layout",   module_unit: "M", identity: hash(Widget),                   impact: 0x2222 }

// c.cpp
{ kind: "class_abi",      module_unit: "M", identity: hash(Widget),      impact: 0x3333 }

// d.cpp
{ kind: "class_property", module_unit: "M", identity: hash(Widget), impact: 0x4444 }

// e.cpp
{ kind: "type_category",  module_unit: "M", identity: hash(Widget),  impact: 0x1111 }
{ kind: "member_lookup",  module_unit: "M", identity: hash(Widget, "foo"),            impact: 0x5555,
  member_lookup: { record_module: "M", record_identity: hash(Widget), name: "foo" } }
```

We designed different kinds of dependencies to model real dependencies more carefully and avoid unnecessary recompilations as much as possible.

For the example of `a.cpp`:

```C++
import M;
Widget *p = nullptr;
```

The dependency is:

```
{ kind: "type_category",  module_unit: "M", identity: hash(Widget),  impact: 0x1111 }
```

It only uses the pointer. It doesn't matter if we add or remove members from `Widget` as long as the type category remains the same. Here, the category refers to whether `Widget` is a class (or a struct), a union, an enum, or a scoped enum.

So it shows the impact hash function is actually a two argument function instead of one

```
ImpactHash(Entity, Kind)
```

For the example of `b.cpp`:

```C++
import M;
int s = sizeof(Widget);
```

The dependency is:

```
{ kind: "class_layout",   module_unit: "M", identity: hash(Widget),                   impact: 0x2222 }
```

Here it only uses the size of `Widget`. It doesn't matter if we add or remove members from `Widget` as long as the memory layout remains the same. However, to avoid too many fine-grained dependency kinds, we didn't introduce a `class_size` dependency kind. Instead, we
used a dependency kind with a larger granularity, called `class_layout`, to model the layout of the class.

The `class_layout` dependency kind computes the offset and types of each non-static data member of the class (and also the alignment and size of the class). So that the impact hash won't change if we add more or remove functions. But it will change if we add or remove non-static data members.

Therefore, even if the size of `Widget` stays the same but its layout changes, we will still rebuild for the example above, even though that may be technically unnecessary. These are simply tradeoffs.

For the example of `c.cpp`:

```C++
import M;
extern void sink(Widget w);
void call(Widget w) { sink(w); }
```

the dependency is:

```
{ kind: "class_abi",      module_unit: "M", identity: hash(Widget),      impact: 0x3333 }
```

The `class_abi` dependency kind models the ABI impact of the class. It includes the `class_layout` dependency kind and also
ABI attributes (`[[clang::trivial_abi]]`, `canPassInRegisters`, `isParamDestroyedInCallee`, ...), the interfaces and orders of all virtual functions, `final` / `isPolymorphic` / `isAbstract`, if these special member functions are trivial and so on.

For the example of `d.cpp`:

```C++
import M;
static_assert(__is_aggregate(Widget));
static_assert(__is_trivially_copyable(Widget));
```

the dependency is:

```
{ kind: "class_property", module_unit: "M", identity: hash(Widget), impact: 0x4444 }
```

Here, the `class_property` dependency kind models compile-time properties, e.g., `isEmpty`, `isAggregate`, `isStandardLayout`, `isPolymorphic`, `isAbstract`, `isTriviallyRelocatable`, `hasUserDeclaredConstructor`/`Destructor`, and so on. It is not mutually exclusive with the `class_abi` dependency kind.

For the example of `e.cpp`:

```C++
import M;
void use(Widget *w) { w->foo(); }
```

the dependency is:

```
{ kind: "type_category",  module_unit: "M", identity: hash(Widget),  impact: 0x1111 }
{ kind: "member_lookup",  module_unit: "M", identity: hash(Widget, "foo"),            impact: 0x5555,
  lookup_recipe: { record_module: "M", record_identity: hash(Widget), name: "foo" } }
```

In the example, we introduced a new kind `member_lookup`. It models the dependency of the lookup of `Widget::foo`. For example, if we add a new function `foo(int)` to `Widget`, the impact hash of the `member_lookup` dependency will change even if we can know it is fine to not change for this specific case. Because what we are modeling is the lookup itself.

For this specific case, it can be more precise. But our overall principles are it is fine to recompile something which may not be needed, but it is a bug if we skip some necessary. We have many similar fallback mechanism.

#### Example 3: Overload

For example,

```C++
// M.cppm
export module M;
export namespace ns {
  inline void f(long) { /* body 1 */ }
}

// N.cppm
export module N;
export namespace ns {
  inline void f(double) { /* body 2 */ }
}

// P.cppm
export module P;
export namespace ns {
  struct Tag {
    operator long() const { return 0; }
  };
}

// Q.cppm
export module Q;
```

```C++
// a.cpp
import M;
import N;
import P;
import Q;
void use_a(ns::Tag t) {
  ns::f(1L);
  f(t);     
}

// b.cpp
import M;
import N;
import Q;
void use_b() {
  ns::f(1.0);
}
```

The dependencies are:

```
// a.cpp (imports M, N, P)
{ kind: "overload",  scope: "ns", name: "f", impact: 0x3333 }   // {M::f(long), N::f(double)}
{ kind: "function",  module: "M", identity: ID(M::ns::f(long)),            impact: 0xaaaa }
{ kind: "class_abi", module: "P", identity: ID(P::ns::Tag),                impact: 0xcccc }
{ kind: "function",  module: "P", identity: ID(P::ns::Tag::operator long), impact: 0xdddd }


// b.cpp (imports M, N)
{ kind: "overload", scope: "ns", name: "f", impact: 0x3333 }   // same set {M::f(long), N::f(double)}
{ kind: "function", module: "N", identity: ID(N::ns::f(double)), impact: 0xbbbb }
```

The `overload` dependency kind tracks the set of function interfaces in the lookup scope.

That means if we change the body of `ns::f(double)@N`, the `overload` hash above won't change, but the impact hash of `ns::f(double)@N` will. As a result, `a.cpp` won't be rebuilt, but `b.cpp` will.

And if we change module `Q` to:

```C++
export module Q;
export namespace ns {
  inline void f(char) { /* body 3 */ }
}
```

the `overload` hash for `ns::f` will change. Then both `a.cpp` and `b.cpp` will be rebuilt.

## Implementations

Clang: [clang-rebuild-query](https://github.com/ChuanqiXu9/llvm-project/tree/clang-rebuild-query)

Bazel: [clang-rebuild-query](https://github.com/PikachuHyA/bazel/tree/clang-rebuild-query)

Rules_cc: [clang-rebuild-query](https://github.com/PikachuHyA/rules_cc/tree/clang-rebuild-query)

Honestly, the implementation is heavily AI-generated. But we came up with the whole design. Also, the above implementation is cherry-picked from the real toolchains on which we perform our experiments.

BTW, we got the idea independently. We later learned that this is not a new idea, or even a mature one, in programming languages. For example, Rust, Zig, and Haskell have something similar. In another direction, this shows that the idea itself makes sense.

### Compiler Interface

When we invoke Clang to compile a TU that imports module units, we can pass `-ftu-snapshot-output=<path>` to ask the compiler to generate a TUSnapshot for this TU. For example,

```
$ clang++ -std=c++20 -c a.cpp -o a.o \
     -fmodule-file=M=M.pcm \
     -ftu-snapshot-output=a.snapshot
```

The `.snapshot` format is an LLVM bitcode file. If you want a more readable representation, you can pass `-ftu-snapshot-format=json` to generate the snapshot in JSON format. BTW, we initially used JSON, but found that these snapshot files were quite large.

When the build system wants to rebuild a TU, it can invoke the compiler to perform a query if it finds the corresponding snapshot.

```
$ clang++ -std=c++20 -query-module-rebuild-info \
        -fmodule-rebuild-query-snapshot=a.snapshot \
        -fmodule-file=M=M.new.pcm \
        [-fmodule-rebuild-query-unchanged-modules=unchanged.json] \
        [-fmodule-rebuild-query-reasons] \
        a.cpp
```

Here `-fmodule-rebuild-query-unchanged-modules=unchanged.json` is an optimization hint to tell compilers to skip loading certain module units that are known to be unchanged, potentially reducing the query time.

`[-fmodule-rebuild-query-reasons]` is used to get a reason why the compiler thinks a module unit needs to be rebuilt.

If the compiler thinks it is fine not to rebuild, the above invocation returns:

```json
{
  "version": 1,
  "needs_rebuild": false
}
```

And if the compiler thinks it needs to be rebuilt, `"needs_rebuild"` in the above output will be `true`.

If the `[-fmodule-rebuild-query-reasons]` is used, some examples will be:

```json
{
  "version": 1,
  "needs_rebuild": true,
  "reasons": [
    {
      "kind": "decl-impact-changed",
      "module_unit": "M",
      "identity": "0x7f3a91c04b28e5d1",
      "decl_kind": "function",
      "display_name": "foo",
      "source": "sema",
      "detail": "function-impact-changed"
    }
  ]
}
```

```json
{
  "version": 1,
  "needs_rebuild": true,
  "reasons": [
    {
      "kind": "decl-missing",
      "module_unit": "M",
      "identity": "0x7f3a91c04b28e5d1",
      "decl_kind": "function",
      "display_name": "foo",
      "source": "sema",
      "detail": "decl-impact-missing"
    }
  ]
}
```

```json
{
  "version": 1,
  "needs_rebuild": true,
  "reasons": [
    {
      "kind": "module-missing",
      "module_unit": "M",
      "display_name": "M",
      "detail": "module-file-not-found-for:M"
    }
  ]
}
```

This is helpful for debugging.

## Experiment Setup

It is easy to construct a case where our technique speeds up compilation by 100x, 1,000x, or more by updating a comment or adding a new function nobody uses at the bottom of the dependency tree. But this is not representative of real-world scenarios.

To measure the impact of the technique in real life instead of constructing an artificial case, we ran an experiment on our internal real-world projects using 200 consecutive commits. The first commit is a cold start, and the subsequent commits simulate incremental changes. Caching is enabled.

The project contains **~46,000 tracked files** totaling **~15.0 million lines**. C and C++ form the core of the codebase, with **~7.0 million lines across 20,590 files** (excluding third-party dependencies pulled by Bazel at compile time), alongside substantial Python, SQL, Java, Rust, Go, and Protocol Buffers code.

The C++20 Modules codebase is roughly 2.5M LoC. There are 1.7M LoC of C projects. The remaining C++ lines come from other source projects that we modified deeply. We intentionally did not rewrite them as C++20 modules to make it easy to sync with the corresponding upstreams.

We've already enabled reduced BMI for a long time.

Of the 200 commits, the first is a cold start without cache, and one commit leads to a compilation failure. Therefore, we compare 198 commits.

For correctness, all tests pass. We also compared the `.text` sections of the generated binaries, which showed that they are bitwise equal.

The experiment was conducted on a 96-core machine.

## Experiment Results

Cold Start:

| Metric | Baseline | Rebuild Query | Delta |
|---|---:|---:|---:|
| Wall-clock time | 2,287.3 s (38.1 min) | 2,333.3 s (38.9 min) | +2.0% |
| Total CPU time | 42.44 CPU·h | 45.14 CPU·h | +6.3% |
| Total C++ compile + link work CPU hours | 32.83 CPU·h | 34.88 CPU·h | +6.2% |

In the cold start, compilation time increases. This is expected because we add substantially more work on the compiler side. However, the following numbers show that this is worthwhile.

End-to-End Incremental Build Results (198 Comparable Commits):

| Metric | Baseline | Rebuild Query | Delta |
|---|---:|---:|---:|
| **Total wall-clock time** | **12.97 h** | **8.50 h** | **-34.4%** |
| Mean wall-clock time / commit | 235.8 s (3.93 min) | 154.6 s (2.58 min) | -34.4% |
| Wall-clock time P50 / P75 / P90 / P95 | 54.6s / 292.0s / 908.9s / 1,026.7s | 49.0s / 156.1s / 484.0s / 598.2s | -10.3% / -46.5% / **-46.7%** / -41.7% |
| **Total CPU time** | **813.07 CPU·h** | **539.88 CPU·h** | **-33.6%** |
| **Total C++ build tasks (Compile + Link)** | **263,807** | **94,998** | **-64.0%** |
| — C++ compilation tasks | 262,388 | 93,805 | **-64.2%** |
| &nbsp;&nbsp;&nbsp;&nbsp;— C++ TU compilations | 183,562 | 79,125 | -56.9% |
| &nbsp;&nbsp;&nbsp;&nbsp;— C++20 BMI compilations | 78,826 | 14,680 | -81.4% |
| — C++ Link / Archive tasks | 1,419 | 1,193 | -15.9% |
| **Total C++ compile + link work CPU hours** | **801.27 CPU·h** | **427.44 CPU·h** | **-46.7%** |
| — C++ compilation work (TU + BMI) | 799.48 CPU·h | 425.78 CPU·h | -46.7% |
| — C++ linking / archiving work | 1.79 CPU·h | 1.66 CPU·h | -7.4% |
| **Total critical path time** | **9.64 h** | **4.93 h** | **-48.9%** |
| **C++ critical path time (Compile + Link)** | **8.72 h** | **3.34 h** | **-61.7%** |
| — C++ compilation on critical path | 8.17 h | 2.66 h | -67.5% |
| — C++ linking on critical path | 0.54 h | 0.68 h | +26.1% |

We can see that the number of C++ compilation tasks reduces by 64%, and the critical-path time for C++ compilation reduces by 61.7%.

BTW, the increase in C++ linking on the critical path (+26.1%) may be a critical-path shift. As both the total linking task number and the link time decreases.

Also there we can find the total wall clock improvement is less than the improvement in C++ compilation tasks. An important reason is the cost of query. In the above experiment, there were 187,734 query invocations, each taking 1.37s on average. Although we have an 89.8% reuse rate, the overall overhead is still high. We've done a lot of optimizations, but there may be room for further optimization. The major cost of the query is that the compiler needs to load all the BMIs and perform many complex queries.

And there are projects which will not be affected by the Rebuild Query Mechanism. After filtering these subprojects across all 198 commits, we get:

| Metric (Modularized Subprojects, $n = 198$) | Baseline | Rebuild Query | Delta |
|---|---:|---:|---:|
| **Total C++ build tasks (Compile + Link)** | **223,093** | **55,810** | **-75.0%** |
| — C++ compilation tasks (TU + BMI) | 221,973 | 54,919 | -75.3% |
| · C++ TU compilations | 143,147 | 40,239 | -71.9% |
| · C++20 BMI compilations | 78,826 | 14,680 | -81.4% |
| — C++ Link / Archive tasks | 1,120 | 891 | -20.4% |
| **Total C++ compile + link work CPU hours** | **551.89 CPU·h** | **175.24 CPU·h** | **-68.2%** |
| — C++ compilation work (TU + BMI) | 550.90 CPU·h | 174.37 CPU·h | -68.3% |
| · C++ TU compilation work | 454.18 CPU·h | 150.71 CPU·h | -66.8% |
| · C++20 BMI compilation work | 96.72 CPU·h | 23.66 CPU·h | -75.5% |
| — C++ linking / archiving work | 0.99 CPU·h | 0.87 CPU·h | -12.3% |
| **C++ critical path time (Compile + Link)** | **7.73 h** | **1.82 h** | **-76.5%** |
| — C++ compilation on critical path | 7.43 h | 1.60 h | -78.5% |
| — C++ linking on critical path | 0.31 h | 0.22 h | -26.5% |

We can see that the numbers are even better. Three quarters of C++ compilation tasks are avoided. Both the time spent on the critical path and the total compile time are reduced by around 68% to 76%.

Also, we're curious the number for the changes that fall in the design scope of our rebuild query mechanism. We did another round of filtering by following conditions:

- The change doesn't change the configuration. For example, if the change updates the compiler or adds/changes a compiler flag, compilation will happen regardless.
- Ignoring the task in non-C++20 module projects.

| Metric (Design Scope) | Baseline | Rebuild Query | Delta |
|---|---:|---:|---:|
| **Total C++ build tasks (Compile + Link)** | **139,004** | **14,985** | **-89.2%** |
| — C++ compilation tasks (TU + BMI) | 138,335 | 14,503 | **-89.5%** |
| · C++ TU compilations | 89,558 | 12,526 | -86.0% |
| · C++20 BMI compilations | 48,777 | 1,977 | **-95.9%** |
| — C++ Link / Archive tasks | 669 | 482 | -28.0% |
| **Total C++ compile + link work CPU hours** | **343.43 CPU·h** | **54.22 CPU·h** | **-84.2%** |
| — C++ compilation work (TU + BMI) | 342.85 CPU·h | 53.75 CPU·h | -84.3% |
| · C++ TU compilation work | 284.15 CPU·h | 49.34 CPU·h | -82.6% |
| · C++20 BMI compilation work | 58.69 CPU·h | 4.40 CPU·h | -92.5% |
| — C++ linking / archiving work | 0.58 CPU·h | 0.48 CPU·h | -18.4% |
| **C++ critical path time (Compile + Link)** | **5.02 h** | **0.77 h** | **-84.6%** |
| — C++ compilation on critical path | 4.82 h | 0.64 h | -86.7% |
| — C++ linking on critical path | 0.20 h | 0.13 h | -32.7% |

The results are quite impressive. We reduce C++ compilation tasks by almost 90%, and compilation time is reduced by roughly 85%.

## Some Discussions

### Debug Line Information or Source Location

This may be the most challenging part. For example,

```C++
export module M;

export inline int foo() {
    return 42;
}
```

```C++
// test.cpp
import M;
int test() {
    return foo();
}
```

And assuming in the compilation of `test.cpp`, the body of `foo()` will be inlined into `test.o` and the debug information (line table) are recorded.

Now we add a new line in M:

```C++
export module M;


export inline int foo() {
    return 42;
}
```

With our mechanism, `test.cpp` will not be rebuilt. However, the debug information recorded in `test.o` will no longer be accurate.

Similar issues may arise with `__LINE__` macro or `std::source_location`, which are commonly used in logging and debugging. Luckily it is easier to detect the bad case like:

```C++
export module M;
export inline int foo() { return __LINE__; }
```

After we add a line before the function definition. The compiler is technically able to detect the change. The unluckily thing is, if the corresponding case lives in the template, the change will flush all the instantiations of that template, causing potentially significant recompilations, while a lot of such use case of `__LINE__` macro or `std::source_location` are majorly used for logging.

The possible alternatives are:

1. We can't tolerate such problems at all. Then the technique may not be very useful. (The implicit template instantiations are inline).
2. For debug information, maybe we can invent some new mechanism to deal with it. And we can majorly use it during development. Before release it, we will rebuild everything cleanly.

### Whether or Not to Import Function Body

Previously, we discussed whether or not to import non-inline function bodies in SG15. Here, non-inline refers to the linkage properties. The conclusion was that we shouldn't import non-inline function bodies from other BMIs. The reason at that time was that it breaks ABI boundaries. Our experiment shows that the performance impact is insignificant with ThinLTO in real-world projects. In fact, we observed tiny performance gains without understanding why.

Not all people are happy about the decision. They think this hurts the performance and not all people want to enable LTO.

With this technique, it shows that the decision helps a lot. We can modify the body of a non-inline function without affecting downstream users.

### It may be interesting to integrate compiler into build systems

Modules are intended to avoid redundant compilations for different files in a single build.

The rebuild query mechanism is intended to avoid redundant recompilations across different builds with a consistent cache.

However, we can still see a lot of redundant computations in builds. For example, `std::vector` will be parsed repeatedly. Even if we use modules, `std::vector` will still be deserialized many times.

We had an idea to build the compiler as a build system (or vice versa, to integrate the compiler into the build system), so that we could avoid many more repeated computations.

For example, the query cost mentioned above may naturally disappear if we make the query and compilation a single process.

There are many other cases, such as duplicated template instantiations and duplicated compiler optimizations.

### Why not just asking the compiler to do the job?

Initially we thought about a solution to ask the compiler to do every job. e.g., the compiler just read the inputs and if it sees there is corresponding output and corresponding TUSnapshot, the compiler will compare the inputs with the snapshot, and the compiler can exit from the compilation directly if the compiler think it is fine.

The solution sounds neat. It doesn't need to modify the build system and everything just works. But when we look into it, we find several issues:

1. Bazel will put everything into a sandbox. The compiler can't see the previous outputs.
2. The compiler needs to track all dependencies and states. This is more complex. As currently, the build system can track toolchains, source files, header files and compile options. The compiler needs to make it a tiny build system to manage all these aspects itself.
3. If the compiler modify the mtime of the file, some mtime based build system would be confused. If the compiler didn't modify the mtime, the mtime of the downstream file maybe older than the upstream file, where the build system thinks invalid and may trigger whole rebuilds. The build system still needs to be modified to figure out the new compilation models.
4. In sandboxed build, there will be multiple outputs including diagnostic messages to reply the warnings. If the compiler returns early and the bazel wasn't modified, the stored warning messages will be flushed out. The same issues may happen for other outputs.

So our conclusion was, it may be technical possible to let the compiler to handle all things, but that only works for a small POC. In real world complex applications, the build system must have an explicit mind model for this.

## Summary and Future Work

We think the result is pretty good, and we can call it stable to some degree because it consistently works in a large real-world project with hundreds of commits.

We're hoping to contribute this upstream. But, as with many other module features, end users can't use this feature without proper build system support. So we're seeking support from build system maintainers and owners, especially Bazel maintainers, as we already have a Bazel implementation. If a number of build systems and users support this, and more people are interested in this direction, we can try to upstream it.
