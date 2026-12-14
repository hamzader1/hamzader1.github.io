---
title: "Ownership as Architecture: A Catalog of Low-Level, Scalable Design Patterns in Rust"
pubDate: 2026-12-14
tags: [rust, systems]
draft: false
author: "Hamza"
---


# Ownership as Architecture: A Catalog of Low-Level, Scalable Design Patterns in Rust

**Abstract.** Classical object-oriented design patterns (Gamma et al., 1994) assume a runtime in which aliasing and mutation are unconstrained and the garbage collector or the programmer's discipline prevents catastrophe. Rust inverts this assumption: aliasing and mutation are constrained *by the type system*, and memory, resources, and thread-safety obligations are discharged at compile time. This changes what a "design pattern" is. In Rust, the most durable patterns are not object collaborations but **type-level protocols**, **ownership topologies**, and **audited unsafe kernels**. This

paper presents a catalog of twenty patterns organized into five layers (representation, protocol, concurrency, system boundary, architecture), each described with intent, mechanism, working code, cost model, and failure modes. We argue that scalable Rust systems, in both performance and codebase size, follow from three principles: (1) *encode invariants in types so the compiler enforces them*, a(2) *choose an explicit ownership topology for every piece of shared state*, and (3) *confine* `unsafe` *to small, documented, testable kernels*. The paper closes with a reference architecture, a decision matrix, an anti-pattern list, and a verification checklist intended for use as a project foundation.

**Keywords:** Rust, design patterns, ownership, affine types, typestate, zero-cost abstractions, lock-free programming, arena allocation, systems architecture

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Theoretical Foundations](#2-theoretical-foundations)
3. [Methodology and Pattern Template](#3-methodology-and-pattern-template)
4. [Layer I: Representation Patterns](#4-layer-i-representation-patterns)
5. [Layer II: Protocol and Abstraction Patterns](#5-layer-ii-protocol-and-abstraction-patterns)
6. [Layer III: Concurrency Patterns](#6-layer-iii-concurrency-patterns)
7. [Layer IV: System-Boundary Patterns](#7-layer-iv-system-boundary-patterns)
8. [Layer V: Architectural Patterns](#8-layer-v-architectural-patterns)
9. [Performance Engineering Methodology](#9-performance-engineering-methodology)
10. [Reference Architecture](#10-reference-architecture)
11. [Decision Matrix](#11-decision-matrix)
12. [Anti-Patterns](#12-anti-patterns)
13. [Verification Checklist](#13-verification-checklist)
14. [Threats to Validity](#14-threats-to-validity)
15. [Conclusion](#15-conclusion)
16. [References](#16-references)

---

## 1. Introduction

### 1.1 Motivation

Systems software must satisfy three constraints that are historically in tension: **performance** (predictable latency, cache-aware layout, no hidden allocation), **safety** (no use-after-free, data races, or type confusion), and **maintainability** (the codebase must remain understandable as it grows from thousands to hundreds of thousands of lines). C and C++ achieve the first and, with heroic discipline, the third. Managed languages achieve the second and third while surrendering control over the first. Rust's claim is that all three can be had simultaneously, but only if the programmer designs *with* the ownership system rather than against it.

Experience reports consistently show that newcomers fight the borrow checker because they import patterns from other languages: parent pointers in trees, observer lists holding references to subjects, shared mutable singletons. These designs encode *cyclic or ambiguous ownership*, which Rust refuses to accept. The productive response is not to wrap everything in `Rc<RefCell<T>>` but to adopt patterns whose ownership structure is a tree or a DAG with explicit indirection where graphs are needed.

### 1.2 Research Questions

- **RQ1.** Which design patterns arise naturally from Rust's ownership and trait system, and how do they differ from their GoF counterparts?
- **RQ2.** Which patterns preserve scalability, in throughput, core count, and code size, and what are their cost models?
- **RQ3.** How should `unsafe` code be structured so that the safety guarantees of the surrounding program remain intact?

### 1.3 Contributions

1. A five-layer taxonomy of low-level Rust patterns (§3).
2. Twenty patterns with compilable reference implementations (§4–§8).
3. A reference architecture composing the patterns (§10) and a decision matrix (§11).
4. A verification checklist covering Miri, Loom, Clippy, fuzzing, and benchmarking (§13).

### 1.4 Scope and Assumptions

Code targets **stable Rust ≥ 1.75** (edition 2021; notes are given for edition 2024). Where an external crate is the idiomatic choice it is named, but all core mechanisms are shown using `std`/`core`/`alloc` so the reader understands what the crate is doing. Performance claims are stated qualitatively; this paper deliberately gives no fabricated benchmark numbers (see §9 and §14). Readers should measure on their own hardware.

---

## 2. Theoretical Foundations

### 2.1 Affine Types and Ownership

Rust's core type discipline is **affine**: a value may be used *at most once* unless its type is `Copy`. A move transfers ownership; the source binding becomes unusable. Formally, this corresponds to a substructural type system in which the structural rule of *contraction* (duplicating a hypothesis) is disallowed for non-`Copy` types (Weiss et al., 2019). The practical consequence is that every heap allocation and every resource (file, socket, lock guard) has **exactly one owner** at any program point, and deallocation is deterministic: `Drop::drop` runs when the owner goes out of scope.

### 2.2 Borrowing: Aliasing XOR Mutability

References come in two kinds: shared `&T` and exclusive `&mut T`. The borrow checker enforces the invariant:

> At any program point, for any place, there exist either arbitrarily many shared borrows **or** exactly one mutable borrow, never both.

This is *aliasing XOR mutability*. It is the source of (a) freedom from iterator invalidation and data races, and (b) licence for the compiler to emit `noalias` annotations, enabling optimizations unavailable to C compilers without `restrict`. Semantic models of this discipline for `unsafe` code include Stacked Borrows (Jung et al., 2020) and its successor Tree Borrows; Miri implements checkers for them.

### 2.3 Lifetimes as Region Constraints

Lifetimes are *regions*: sets of program points over which a reference is valid (Matsakis &amp; Klock, 2014). Lifetime parameters on functions and structs express the relationships between inputs and outputs, enabling **zero-copy** APIs whose safety is verified statically (§4.5).

### 2.4 Traits, Monomorphization, and Zero-Cost Abstraction

Generic code over a trait bound is *monomorphized*: the compiler emits a specialized copy per concrete type, enabling inlining and eliminating dynamic dispatch. Stroustrup's formulation, "what you don't use, you don't pay for; and what you do use, you couldn't hand-code any better", is the design target. The price is binary size and compile time, which is why §5.3 prescribes *static dispatch by default and dynamic dispatch at deliberate seams*.

### 2.5 `Send` and `Sync`: Thread Safety as a Type Property

- `T: Send` means ownership of a `T` may be transferred to another thread.
- `T: Sync` means `&T` may be shared across threads (equivalently, `&T: Send`).

Both are **auto traits** derived structurally and are `unsafe` to implement manually. Data-race freedom therefore reduces to a type-checking problem. `Rc<T>` is `!Send` because its reference count is non-atomic; `Arc<T>` is `Send` only if `T: Send + Sync`. RustBelt (Jung et al., 2018) gives a machine-checked proof that the core type system, together with a library of `unsafe` primitives satisfying their stated contracts, is sound.

### 2.6 Summary: From Language Mechanism to Design Consequence

| Rust mechanism | Guarantee | Resulting design pressure |
| -------------------- | --------------------- | -------------------------------------------- |
| Move semantics | Single owner | Prefer trees/DAGs; use handles for graphs |
| `&mut T` exclusivity | No aliased mutation | Split borrows; return indices not references |
| `Drop` | Deterministic cleanup | RAII guards for every resource |
| Lifetimes | Reference validity | Borrowed views instead of copies |
| Monomorphization | Static dispatch | Generics for hot paths, `dyn` at seams |
| `Send`/`Sync` | Data-race freedom | Ownership transfer or sharded shared state |
| `unsafe` blocks | Local trust boundary | Small audited kernels with safe wrappers |
| Exhaustive `match` | Total case analysis | Enums for closed variant sets |

---

## 3. Methodology and Pattern Template

### 3.1 Taxonomy

Patterns are grouped by the *kind of problem* they solve and, correspondingly, by *where they act*:

| Layer | Concern | Enforced by | Patterns |
| --------------------- | ---------------------------------------------- | ----------------------- | -------- |
| **I. Representation** | How data is laid out and referred to | Types, layout | P1–P6 |
| **II. Protocol** | Which operations are legal when | Traits, generics, enums | P7–P12 |
| **III. Concurrency** | How state is shared or transferred | `Send`/`Sync`, atomics | P13–P16 |
| **IV. Boundary** | Where Rust meets raw memory or other languages | `unsafe`, `repr`, FFI | P17–P18 |
| **V. Architecture** | How components and crates compose | Traits, crate graph | P19–P20 |

### 3.2 Template

Each pattern is presented as: **Intent → Problem → Mechanism → Implementation → Cost model → Failure modes / when not to use**.

---

## 4. Layer I: Representation Patterns

### P1. Newtype and Phantom-Typed Identifiers

**Intent.** Make semantically distinct values with identical machine representations *non-interchangeable* at compile time, at zero runtime cost.

**Problem.** A function `fn transfer(from: u64, to: u64, amount: u64)` accepts any permutation of its arguments. Primitive obsession is a major source of logic bugs that no memory-safety system can catch.

**Mechanism.** A single-field tuple struct has the same layout as its field (with `#[repr(transparent)]` guaranteeing it). Adding a `PhantomData` type parameter creates a *family* of distinct ID types from one definition.

```rust
use std::fmt;
use std::marker::PhantomData;

/// A typed identifier. `fn() -> T` in PhantomData makes `Id<T>` covariant in `T`
/// and independent of `T`'s auto-traits (Send/Sync), since no `T` is stored.
#[repr(transparent)]
pub struct Id<T> {
    raw: u32,
    _marker: PhantomData<fn() -> T>,
}

impl<T> Id<T> {
    pub const fn new(raw: u32) -> Self { Id { raw, _marker: PhantomData } }
    pub const fn get(self) -> u32 { self.raw }
}

// Manual impls avoid the spurious `T: Clone/Copy/...` bounds that #[derive] adds.
impl<T> Clone for Id<T> { fn clone(&self) -> Self { *self } }
impl<T> Copy for Id<T> {}
impl<T> PartialEq for Id<T> { fn eq(&self, o: &Self) -> bool { self.raw == o.raw } }
impl<T> Eq for Id<T> {}
impl<T> std::hash::Hash for Id<T> {
    fn hash<H: std::hash::Hasher>(&self, h: &mut H) { self.raw.hash(h) }
}
impl<T> fmt::Debug for Id<T> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result { write!(f, "Id({})", self.raw) }
}

pub struct User;
pub struct Order;

fn ship(_user: Id<User>, _order: Id<Order>) {}

fn demo() {
    let u: Id<User> = Id::new(7);
    let o: Id<Order> = Id::new(42);
    ship(u, o);
    // ship(o, u); // compile error: expected Id<User>, found Id<Order>
}
```

**Cost model.** Zero: identical layout and codegen to `u32`.

**Failure modes.** Over-use creates conversion boilerplate. Reserve newtypes for values that cross API boundaries or carry units/validity invariants. Use *validating constructors* (`TryFrom`) when the newtype enforces a range or format; keep the field private so the invariant cannot be bypassed.

---

### P2. Make Illegal States Unrepresentable (Algebraic Data Types)

**Intent.** Model a domain so that invalid combinations of fields cannot be constructed.

**Problem.** A struct with `is_connected: bool`, `socket: Option<Socket>`, and `error: Option<Error>` admits 8 states, only 3 of which are meaningful.

**Mechanism.** A sum type (`enum`) carries *only* the data relevant to each variant; `match` exhaustiveness forces every consumer to handle every case, including those added later.

```rust
use std::net::TcpStream;
use std::time::Instant;

pub enum Link {
    Idle,
    Connecting { started: Instant },
    Up { stream: TcpStream, since: Instant },
    Failed { reason: std::io::ErrorKind },
}

impl Link {
    pub fn describe(&self) -> &'static str {
        match self {
            Link::Idle => "idle",
            Link::Connecting { .. } => "connecting",
            Link::Up { .. } => "up",
            Link::Failed { .. } => "failed",
            // Adding a variant makes this match a compile error until handled.
        }
    }
}
```

**Layout note.** An enum occupies the size of its largest variant plus a discriminant (subject to niche optimization: `Option<Box<T>>` and `Option<&T>` are pointer-sized). Large rarely-used variants should be boxed to keep the common case small; verify with `std::mem::size_of`.

**Closed vs. open.** Enums are the right tool when the set of variants is *closed* (you control all cases). When third parties must add cases, use traits (P9).

---

### P3. Generational Arena with Handles (Index-Based Graphs)

**Intent.** Represent graphs, trees with parent links, and entity collections without reference cycles, `Rc<RefCell<_>>`, or `unsafe`, while detecting stale references.

**Problem.** Rust forbids a node from holding a `&mut` to its parent while the parent owns the node. Pointer-based cyclic structures fight the borrow checker; reference counting adds runtime cost and leaks cycles.

**Mechanism.** Store all nodes in one `Vec`. Refer to nodes by **handle** (index + generation). The arena owns all data (a single owner), handles are `Copy` plain data (no borrow), and a *generation counter* makes use-after-free detectable: removing a slot bumps its generation, so old handles fail validation. This is the foundation of Entity-Component-System designs (Nystrom, 2014; Bevy) and many compilers' IR storage.

```rust
use std::marker::PhantomData;

pub struct Handle<T> {
    index: u32,
    generation: u32,
    _m: PhantomData<fn() -> T>,
}
impl<T> Clone for Handle<T> { fn clone(&self) -> Self { *self } }
impl<T> Copy for Handle<T> {}
impl<T> PartialEq for Handle<T> {
    fn eq(&self, o: &Self) -> bool { self.index == o.index && self.generation == o.generation }
}
impl<T> Eq for Handle<T> {}

struct Entry<T> {
    generation: u32,
    value: Option<T>,
}

pub struct Arena<T> {
    entries: Vec<Entry<T>>,
    free: Vec<u32>,
    len: usize,
}

impl<T> Default for Arena<T> {
    fn default() -> Self { Arena { entries: Vec::new(), free: Vec::new(), len: 0 } }
}

impl<T> Arena<T> {
    pub fn new() -> Self { Self::default() }
    pub fn len(&self) -> usize { self.len }
    pub fn is_empty(&self) -> bool { self.len == 0 }

    pub fn insert(&mut self, value: T) -> Handle<T> {
        self.len += 1;
        if let Some(index) = self.free.pop() {
            let e = &mut self.entries[index as usize];
            e.value = Some(value);
            Handle { index, generation: e.generation, _m: PhantomData }
        } else {
            let index = u32::try_from(self.entries.len()).expect("arena full");
            self.entries.push(Entry { generation: 0, value: Some(value) });
            Handle { index, generation: 0, _m: PhantomData }
        }
    }

    pub fn get(&self, h: Handle<T>) -> Option<&T> {
        let e = self.entries.get(h.index as usize)?;
        if e.generation == h.generation { e.value.as_ref() } else { None }
    }

    pub fn get_mut(&mut self, h: Handle<T>) -> Option<&mut T> {
        let e = self.entries.get_mut(h.index as usize)?;
        if e.generation == h.generation { e.value.as_mut() } else { None }
    }

    pub fn remove(&mut self, h: Handle<T>) -> Option<T> {
        let e = self.entries.get_mut(h.index as usize)?;
        if e.generation != h.generation { return None; }
        let v = e.value.take()?;
        e.generation = e.generation.wrapping_add(1);
        self.free.push(h.index);
        self.len -= 1;
        Some(v)
    }

    pub fn iter(&self) -> impl Iterator<Item = (Handle<T>, &T)> {
        self.entries.iter().enumerate().filter_map(|(i, e)| {
            e.value.as_ref().map(|v| {
                (Handle { index: i as u32, generation: e.generation, _m: PhantomData }, v)
            })
        })
    }
}

// A tree with parent links, no Rc, no unsafe, no cycles in ownership:
struct Node {
    name: String,
    parent: Option<Handle<Node>>,
    children: Vec<Handle<Node>>,
}

fn add_child(tree: &mut Arena<Node>, parent: Handle<Node>, name: &str) -> Option<Handle<Node>> {
    let child = tree.insert(Node { name: name.to_owned(), parent: Some(parent), children: vec![] });
    tree.get_mut(parent)?.children.push(child);
    Some(child)
}
```

**Cost model.** Contiguous storage gives good cache locality for iteration; insertion is amortized O(1); lookup is O(1) with one bounds check and one generation compare. Memory is reused through the free list.

**Failure modes.** (1) Generation wrap-around after 2³² reuses of one slot can in principle revalidate an ancient handle; use `u64` generations if handles are long-lived. (2) Handles are not tied to a particular arena instance, so mixing arenas is a logic error; a branded-lifetime variant can eliminate that at the cost of ergonomics. (3) Production use should prefer a vetted crate (`slotmap`, `generational-arena`, `thunderdome`) once the mechanism is understood.

---

### P4. Struct-of-Arrays (Data-Oriented Layout)

**Intent.** Maximize cache efficiency and enable auto-vectorization when many homogeneous items are processed in bulk.

**Problem.** `Vec<Particle>` with `struct Particle { pos: [f32; 2], vel: [f32; 2], mass: f32, name: String, ... }` loads cold fields (`name`) into the cache while a hot loop touches only `pos` and `vel`.

**Mechanism.** Transpose to one `Vec` per field (Array-of-Structs → Struct-of-Arrays). Hot loops stream through only the fields they need.

```rust
pub struct Particles {
    x: Vec<f32>,
    y: Vec<f32>,
    vx: Vec<f32>,
    vy: Vec<f32>,
}

impl Particles {
    pub fn step(&mut self, dt: f32) {
        // Disjoint field borrows: the borrow checker permits simultaneous
        // &mut to self.x and & to self.vx because they are different places.
        for (x, vx) in self.x.iter_mut().zip(&self.vx) { *x += *vx * dt; }
        for (y, vy) in self.y.iter_mut().zip(&self.vy) { *y += *vy * dt; }
    }
}
```

**Interaction with P3.** An arena of SoA columns indexed by handle is essentially an ECS. Rust's disjoint-field borrowing makes SoA more ergonomic than in most languages; iterator `zip` chains over slices are routinely auto-vectorized by LLVM.

**Failure modes.** Random access to *all* fields of one element touches several cache lines; if access is element-wise rather than column-wise, AoS may win. Measure (§9).

---

### P5. Zero-Copy Borrowed Views

**Intent.** Parse or process external data without allocating or copying, while remaining memory-safe.

**Problem.** Network and file parsers commonly copy every field into owned `String`/`Vec<u8>`, producing allocation pressure proportional to input size.

**Mechanism.** Parsed structures hold `&'a [u8]` or `&'a str` slices into the input buffer. The lifetime parameter `'a` ties the parsed view to the buffer, so the compiler prevents the buffer from being freed or mutated while views exist.

```rust
#[derive(Debug, PartialEq, Eq)]
pub enum ParseError {
    Truncated,
    BadMagic,
}

#[derive(Debug)]
pub struct Frame<'a> {
    pub payload: &'a [u8],
}

const MAGIC: &[u8; 4] = b"FRM1";

/// Wire format: 4-byte magic | u32 little-endian length | payload.
pub fn parse(buf: &[u8]) -> Result<Frame<'_>, ParseError> {
    let magic = buf.get(..4).ok_or(ParseError::Truncated)?;
    if magic != MAGIC {
        return Err(ParseError::BadMagic);
    }
    let len_bytes: [u8; 4] = buf
        .get(4..8)
        .ok_or(ParseError::Truncated)?
        .try_into()
        .expect("slice of length 4");
    let len = u32::from_le_bytes(len_bytes) as usize;
    let end = 8usize.checked_add(len).ok_or(ParseError::Truncated)?; // overflow-safe
    let payload = buf.get(8..end).ok_or(ParseError::Truncated)?;
    Ok(Frame { payload })
}
```

Observe three robustness idioms: `get(range)` instead of indexing (no panic on short input), `checked_add` (no integer overflow on attacker-controlled lengths), and explicit endianness (`from_le_bytes`) rather than pointer casts. For `repr(C)` header structs, prefer `bytemuck`/`zerocopy` over hand-rolled `unsafe` transmutation.

**Cost model.** No allocations; O(1) per field. **Failure modes.** Views cannot outlive the buffer; for data that must escape, offer an `into_owned()` method (or use `Cow<'a, [u8]>`, which borrows when possible and allocates only on demand).

---

### P6. Copy-on-Write and Small-Buffer Optimization

**Intent.** Avoid heap allocation in the common case while retaining generality.

Two std mechanisms apply: `Cow<'a, B>` (borrowed-or-owned; clones only on mutation) and *inline small storage*, implemented in crates such as `smallvec`, `arrayvec`, and `compact_str`, which keep up to N elements on the stack and spill to the heap beyond that. Use `Cow` at API boundaries where most inputs need no modification (for example, string normalization), and small-buffer types where profiling shows many short-lived, short collections (AST child lists, path segments). The trade-off is a larger inline footprint and a branch on each access.

---

## 5. Layer II: Protocol and Abstraction Patterns

### P7. Typestate

**Intent.** Encode an object's *protocol* (which methods are valid in which state) in its type, so that illegal call sequences fail to compile (Strom &amp; Yemini, 1986).

**Mechanism.** Parameterize the type by a state marker. Methods that transition state **consume** `self` (a move) and return the type in the new state; the old binding is thereby invalidated by the affine type system. Methods valid only in some states are defined in `impl` blocks specialized to those states.

```rust
use std::io::{self, Write};
use std::net::{SocketAddr, TcpStream};

pub struct Disconnected { addr: SocketAddr }
pub struct Connected { stream: TcpStream }

pub struct Client<S> { state: S }

impl Client<Disconnected> {
    pub fn new(addr: SocketAddr) -> Self {
        Client { state: Disconnected { addr } }
    }

    /// Consumes the disconnected client; returns a connected one.
    pub fn connect(self) -> io::Result<Client<Connected>> {
        let stream = TcpStream::connect(self.state.addr)?;
        Ok(Client { state: Connected { stream } })
    }
}

impl Client<Connected> {
    pub fn send(&mut self, bytes: &[u8]) -> io::Result<()> {
        self.state.stream.write_all(bytes)
    }

    pub fn disconnect(self) -> io::Result<Client<Disconnected>> {
        let addr = self.state.stream.peer_addr()?;
        Ok(Client { state: Disconnected { addr } })
        // `self.state.stream` is dropped here, closing the socket (RAII).
    }
}

// let c = Client::new(addr);
// c.send(b"x");            // compile error: no method `send` for Client<Disconnected>
// let mut c = c.connect()?; // ok; `c` (old) is moved
// c.send(b"x")?;
```

**Cost model.** Zero runtime overhead: markers are zero-sized (for unit structs) or carry only state-relevant data; transitions are moves, typically optimized to nothing.

**Failure modes.** States known only at *runtime* (e.g., read from a config or network) cannot be statically typed; bridge with an enum that wraps each typed state (`enum AnyClient { Disc(Client<Disconnected>), Conn(Client<Connected>) }`). Proliferating many state parameters makes signatures unwieldy; apply typestate to protocols where misuse is costly (hardware registers, wire protocols, builders with required fields), not to every object.

**Variant: typestate builder.** A builder whose generic parameters record which required fields have been set, with `build()` defined only on the fully-set instantiation, turns "forgot to set a required field" from a runtime error into a compile error.

---

### P8. RAII Guards and Scope Guards

**Intent.** Tie the lifetime of every acquired resource (lock, file, transaction, span, temporary state change) to a value, so release is automatic and exception-safe (panic-safe).

**Mechanism.** Implement `Drop`. Standard examples: `MutexGuard` unlocks on drop; `File` closes on drop. User-defined guards generalize this.

```rust
/// Runs a closure when dropped, including during panic unwinding.
pub struct Defer<F: FnOnce()>(Option<F>);

impl<F: FnOnce()> Defer<F> {
    pub fn new(f: F) -> Self { Defer(Some(f)) }
    /// Disarm: the closure will not run.
    pub fn cancel(mut self) { self.0.take(); }
}

impl<F: FnOnce()> Drop for Defer<F> {
    fn drop(&mut self) {
        if let Some(f) = self.0.take() { f(); }
    }
}

fn critical_section(counter: &std::cell::Cell<u32>) {
    counter.set(counter.get() + 1);
    let _undo = Defer::new(|| counter.set(counter.get() - 1));
    // ... code that may return early or panic; the decrement still happens.
}
```

**Design rules.** (1) `Drop` must not panic (a panic during unwinding aborts). (2) Do not rely on `Drop` for *correctness-critical* effects under `mem::forget` or process abort; leaking is safe in Rust, so guards that uphold *memory safety* (not just cleanliness) need designs robust to leaks (see the "leakpocalypse" resolution of `thread::scoped`). (3) Fallible cleanup (e.g., `flush`) should be an explicit method returning `Result`; `Drop` is the best-effort fallback.

---

### P9. Static Dispatch by Default, Dynamic Dispatch at Seams

**Intent.** Obtain polymorphism with zero overhead on hot paths while retaining runtime flexibility where it is needed.

| | Generics (`T: Trait`) | Trait objects (`dyn Trait`) |
| -------------------------- | --------------------- | --------------------------------------------------------- |
| Dispatch | Static, inlinable | Indirect via vtable |
| Code size | One copy per type | One copy |
| Compile time | Higher | Lower |
| Heterogeneous collections | No (without enum) | Yes (`Vec<Box<dyn T>>`) |
| Object-safety restrictions | None | Required (no generic methods, no `Self` returns by value) |
| Plugin/runtime selection | No | Yes |

**Guideline.** Use generics inside a component (inner loops, per-element work). Use `dyn` at *seams*: plugin boundaries, configuration-selected backends, and places where compile-time or binary-size cost would otherwise explode. A frequent pattern is generic core, `dyn` shell.

```rust
pub trait Storage {
    fn put(&mut self, key: &[u8], value: &[u8]);
    fn get(&self, key: &[u8]) -> Option<Vec<u8>>;
}

// One generic body serves both worlds. `?Sized` admits `dyn Storage` as `S`:
// with a concrete type it is monomorphized and fully inlinable; with a trait
// object it costs one vtable call per `put`.
pub fn ingest<S: Storage + ?Sized>(store: &mut S, records: &[(Vec<u8>, Vec<u8>)]) {
    for (k, v) in records {
        store.put(k, v);
    }
}

// Seam: backend chosen at runtime. The call into `ingest` happens once per *batch*;
// per-record dispatch is indirect, but the batch amortizes everything else.
pub fn ingest_dyn(store: &mut dyn Storage, records: &[(Vec<u8>, Vec<u8>)]) {
    ingest(store, records)
}
```

Without the `?Sized` bound, `ingest` would reject `dyn Storage` (a dynamically-sized type), a common stumbling block. When the hot loop itself must be statically dispatched even behind a seam, dispatch *once* on the concrete type outside the loop (for example, `match backend { Mem(m) => ingest(m, r), Disk(d) => ingest(d, r) }`) so the inner loop is monomorphized.

**Enum dispatch alternative.** For a *closed* set of backends known at compile time, `enum Backend { Mem(MemStore), Disk(DiskStore) }` with a delegating `impl Storage` offers static-style dispatch (a branch, not an indirect call), exhaustive checking, and no heap allocation.

---

### P10. Sealed Traits and Extension Traits

**Sealed traits.** Prevent downstream crates from implementing a trait, so you can add methods without a breaking change and rely on a closed set of implementors.

```rust
mod sealed { pub trait Sealed {} }

pub trait Codec: sealed::Sealed {
    fn encode(&self, out: &mut Vec<u8>);
}

pub struct Json;
pub struct Binary;
impl sealed::Sealed for Json {}
impl sealed::Sealed for Binary {}
impl Codec for Json { fn encode(&self, out: &mut Vec<u8>) { out.extend_from_slice(b"{}"); } }
impl Codec for Binary { fn encode(&self, out: &mut Vec<u8>) { out.push(0); } }
// Downstream crates can *use* `Codec` but cannot implement it: `Sealed` is unnameable.
```

**Extension traits.** Add methods to foreign types (including `std` traits) via a trait with a blanket implementation. This is Rust's answer to the open-class/decorator patterns.

```rust
use std::io::{self, Read};

pub trait ReadExt: Read {
    fn read_u32_le(&mut self) -> io::Result<u32> {
        let mut b = [0u8; 4];
        self.read_exact(&mut b)?;
        Ok(u32::from_le_bytes(b))
    }
}
impl<R: Read + ?Sized> ReadExt for R {}
```

Use sealing for *stability of your own API*; use extension traits for *ergonomics over others' types*, and re-export them from a `prelude` module so users get them with one import.

---

### P11. Const Generics for Compile-Time Capacity and Shape

**Intent.** Move sizes and dimensions from runtime values to types so the compiler can unroll, bounds-check statically, and avoid heap allocation.

```rust
pub struct Ring<T: Copy + Default, const N: usize> {
    buf: [T; N],
    head: usize,
    len: usize,
}

impl<T: Copy + Default, const N: usize> Ring<T, N> {
    pub fn new() -> Self { Ring { buf: [T::default(); N], head: 0, len: 0 } }

    pub fn push(&mut self, v: T) {
        let idx = (self.head + self.len) % N;
        if self.len == N {
            self.buf[self.head] = v;               // overwrite oldest
            self.head = (self.head + 1) % N;
        } else {
            self.buf[idx] = v;
            self.len += 1;
        }
    }

    pub fn iter(&self) -> impl Iterator<Item = &T> + '_ {
        (0..self.len).map(move |i| &self.buf[(self.head + i) % N])
    }
}
// Ring<f32, 256> lives entirely on the stack; N is known to the optimizer.
```

Const generics also enable matrices `Matrix<R, C>` whose multiplication type-checks dimensions (`Matrix<A,B> * Matrix<B,C>`), though stable Rust currently limits const *expressions*, so such APIs usually take the shared dimension as a separate parameter rather than computing it.

---

### P12. Layered Error Types

**Intent.** Make failure explicit and composable without exceptions, while giving libraries precise errors and applications convenient ones.

**Mechanism.** `Result<T, E>` plus the `?` operator (which applies `From` to convert errors). Adopt the community-standard split:

- **Libraries:** a *specific enum per module or crate* describing what can go wrong, implementing `std::error::Error`; derive with `thiserror`.
- **Applications/binaries:** a type-erased, context-carrying error (`anyhow::Error`) at the top level, where the goal is to report rather than to branch.

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum StoreError {
    #[error("key not found")]
    NotFound,
    #[error("corrupt record at offset {offset}")]
    Corrupt { offset: u64 },
    #[error(transparent)]
    Io(#[from] std::io::Error), // enables `?` on io::Result
}

pub fn load(path: &std::path::Path) -> Result<Vec<u8>, StoreError> {
    let bytes = std::fs::read(path)?;          // io::Error -> StoreError::Io
    if bytes.is_empty() { return Err(StoreError::Corrupt { offset: 0 }); }
    Ok(bytes)
}
```

**Guidelines.** Reserve `panic!`/`unwrap` for *programmer errors* (violated invariants), never for environmental failure. Mark enums `#[non_exhaustive]` if you intend to add variants without a semver break. In allocation- or latency-critical paths, keep error types small (box rare large payloads) since `Result<T, E>` is as large as the larger variant.

---

## 6. Layer III: Concurrency Patterns

### 6.1 Four Ownership Topologies for Shared State

Concurrency difficulty is, to first approximation, the difficulty of *shared mutable state*. Because Rust makes the sharing structure explicit in types, every piece of state in a concurrent program should be assigned one of four **ownership topologies**, chosen deliberately:

| Topology | Mechanism | Synchronization cost | Scales with cores? | Typical use |
| ------------------- | ----------------------------------- | -------------------------------- | --------------------------- | ------------------------------------ |
| **Transfer** | Move value through a channel | One handoff per message | Yes (state is thread-local) | Actors, pipelines |
| **Partition** | Disjoint ownership per thread/shard | None between partitions | Yes, near-linear | Sharded maps, per-core state |
| **Share immutably** | `Arc<T>`, read-only snapshots | None on read (refcount on clone) | Yes | Config, lookup tables |
| **Share mutably** | `Mutex`/`RwLock`/atomics | Contention-dependent | Limited (Amdahl/USL) | Last resort; small critical sections |

Amdahl's law (1967) bounds speedup by the serial fraction of the work; Gunther's Universal Scalability Law (2007) adds a *coherence* penalty that makes throughput *decrease* past a contention threshold. Both explain why designs should shift state from the bottom row of the table toward the top rows as core counts rise: the cheapest synchronization is the synchronization you structured away.

### P13. Ownership Transfer: Actor / Message-Passing Confinement

**Intent.** Give one thread exclusive ownership of mutable state and let others interact only via messages (Hewitt et al., 1973; Hoare, 1978).

**Mechanism.** The state lives inside a thread (or task) closure. Because it is *moved* in and never shared, no lock is needed and `Send`/`Sync` obligations are trivially met. Requests are `enum` messages; request/response is implemented by sending a reply channel inside the request.

```rust
use std::sync::mpsc::{self, Sender};
use std::thread::{self, JoinHandle};

enum Msg {
    Add(u64),
    Get(Sender<u64>),
    Stop,
}

pub struct CounterHandle {
    tx: Sender<Msg>,
    join: Option<JoinHandle<()>>,
}

impl CounterHandle {
    pub fn spawn() -> Self {
        let (tx, rx) = mpsc::channel();
        let join = thread::spawn(move || {
            let mut total = 0u64; // exclusively owned by this thread; no lock
            for msg in rx {
                match msg {
                    Msg::Add(n) => total = total.saturating_add(n),
                    Msg::Get(reply) => { let _ = reply.send(total); }
                    Msg::Stop => break,
                }
            }
        });
        CounterHandle { tx, join: Some(join) }
    }

    pub fn add(&self, n: u64) { let _ = self.tx.send(Msg::Add(n)); }

    pub fn get(&self) -> Option<u64> {
        let (rtx, rrx) = mpsc::channel();
        self.tx.send(Msg::Get(rtx)).ok()?;
        rrx.recv().ok()
    }
}

impl Drop for CounterHandle {
    fn drop(&mut self) {
        let _ = self.tx.send(Msg::Stop);
        if let Some(j) = self.join.take() { let _ = j.join(); } // RAII: deterministic shutdown
    }
}
```

**Cost model.** One queue operation (and potentially a wake-up) per message; throughput is bounded by the actor's serial processing rate. Batch messages when the per-message work is smaller than the handoff cost.

**Failure modes.** (1) *Unbounded channels* hide overload until memory is exhausted; prefer bounded queues (P16). (2) Request/response cycles between two actors can deadlock; keep the actor graph acyclic or use timeouts. (3) A single hot actor becomes a serial bottleneck; partition (P14) by key.

---

### P14. Sharded Shared State (Partitioning)

**Intent.** Retain shared-memory convenience while dividing contention across many independent locks.

**Mechanism.** Split one logical map into `N` shards, each behind its own `RwLock`; route a key to a shard by hash. Two operations contend only if they hash to the same shard. Pad each shard to its own cache line to avoid *false sharing*, where logically independent locks sit on one line and ping-pong between cores' caches.

```rust
use std::collections::{hash_map::RandomState, HashMap};
use std::hash::{BuildHasher, Hash};
use std::sync::RwLock;

/// Aligns its contents to a cache line. 64 bytes is typical for x86-64;
/// some CPUs (e.g. Apple silicon) use 128. `crossbeam_utils::CachePadded`
/// selects the size per target architecture.
#[repr(align(64))]
pub struct CachePadded<T>(pub T);

pub struct Sharded<K, V> {
    shards: Box<[CachePadded<RwLock<HashMap<K, V>>>]>,
    mask: usize,
    hasher: RandomState,
}

impl<K: Hash + Eq, V> Sharded<K, V> {
    pub fn new(shards: usize) -> Self {
        let n = shards.max(1).next_power_of_two();
        let shards = (0..n)
            .map(|_| CachePadded(RwLock::new(HashMap::new())))
            .collect::<Vec<_>>()
            .into_boxed_slice();
        Sharded { shards, mask: n - 1, hasher: RandomState::new() }
    }

    fn shard(&self, key: &K) -> &RwLock<HashMap<K, V>> {
        let h = self.hasher.hash_one(key) as usize;
        &self.shards[h & self.mask].0
    }

    pub fn insert(&self, key: K, value: V) -> Option<V> {
        self.shard(&key).write().unwrap().insert(key, value)
    }

    /// Borrow the value under the read lock instead of cloning it out.
    pub fn with<R>(&self, key: &K, f: impl FnOnce(Option<&V>) -> R) -> R {
        let guard = self.shard(key).read().unwrap();
        f(guard.get(key))
    }

    pub fn update(&self, key: K, f: impl FnOnce(&mut V))
    where
        V: Default,
    {
        let mut guard = self.shard(&key).write().unwrap();
        f(guard.entry(key).or_default());
    }
}
```

**Design rules.**

1. **Never call unknown code while holding a lock** (callbacks, trait methods you do not control); it invites deadlock and unbounded hold times. The `with`/`update` closures above are acceptable only because the *caller* accepts the contract; document it.
2. **Lock ordering.** If an operation must lock two shards, acquire them in ascending shard-index order everywhere. A global total order on locks eliminates cyclic waits.
3. **Poisoning.** `unwrap()` on a poisoned lock propagates a prior panic. Decide a policy: propagate (treat panics as fatal), or recover with `unwrap_or_else(|e| e.into_inner())` when the protected data stays consistent after a panic.
4. **Shard count.** Choose a power of two comfortably larger than the number of threads (a small multiple is a common starting point), then tune by measurement.
5. For read-mostly data that is replaced wholesale, a *snapshot* design (`Arc<T>` swapped atomically, e.g. with `arc-swap`) lets readers proceed with no lock at all.

**Failure modes.** Skewed key distributions (a few hot keys) defeat sharding; cross-shard invariants (global counters, transactions) reintroduce a global lock. In production prefer `dashmap` or a purpose-built concurrent structure once you understand the trade-offs.

---

### P15. Lock-Free Single-Producer/Single-Consumer Ring Buffer

**Intent.** Move data between exactly two threads with no locks and no allocation per message, the lowest-latency building block of high-throughput pipelines (audio, trading, logging, packet processing).

**Mechanism.** A fixed power-of-two array with a *head* (consumer position) and *tail* (producer position), each an atomic counter written by exactly one side. The producer writes a slot and then *publishes* it with a `Release` store of `tail`; the consumer observes `tail` with an `Acquire` load, which establishes a *happens-before* edge guaranteeing it sees the slot's contents. Symmetrically, the consumer's `Release` store of `head` tells the producer a slot is free.

The **type system encodes the SPSC contract**: `channel` returns a `Producer` and a `Consumer`, neither `Clone`, and each method takes `&mut self`. Multiple producers are therefore a compile error, which is exactly the property the algorithm needs.

```rust
use std::cell::UnsafeCell;
use std::mem::MaybeUninit;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;

// CachePadded as defined in P14.

struct Shared<T> {
    buf: Box<[UnsafeCell<MaybeUninit<T>>]>,
    mask: usize,
    head: CachePadded<AtomicUsize>, // next index to read (written only by Consumer)
    tail: CachePadded<AtomicUsize>, // next index to write (written only by Producer)
}

// SAFETY: The slots in `buf` are accessed through UnsafeCell, but the protocol
// (one Producer, one Consumer, Release/Acquire on head/tail) guarantees that
// a slot is never accessed by both sides at once. Values of type T move across
// threads, so T: Send is required.
unsafe impl<T: Send> Sync for Shared<T> {}

pub struct Producer<T> { shared: Arc<Shared<T>> }
pub struct Consumer<T> { shared: Arc<Shared<T>> }

pub fn channel<T>(capacity: usize) -> (Producer<T>, Consumer<T>) {
    let cap = capacity.max(2).next_power_of_two();
    let buf = (0..cap)
        .map(|_| UnsafeCell::new(MaybeUninit::uninit()))
        .collect::<Vec<_>>()
        .into_boxed_slice();
    let shared = Arc::new(Shared {
        buf,
        mask: cap - 1,
        head: CachePadded(AtomicUsize::new(0)),
        tail: CachePadded(AtomicUsize::new(0)),
    });
    (Producer { shared: Arc::clone(&shared) }, Consumer { shared })
}

impl<T> Producer<T> {
    /// Returns the value back if the queue is full (caller decides: retry, drop, block).
    pub fn push(&mut self, value: T) -> Result<(), T> {
        let s = &*self.shared;
        let tail = s.tail.0.load(Ordering::Relaxed);   // only we write `tail`
        let head = s.head.0.load(Ordering::Acquire);   // pairs with consumer's Release
        if tail.wrapping_sub(head) == s.buf.len() {
            return Err(value);
        }
        // SAFETY: slot `tail & mask` is outside the consumer's readable range
        // [head, tail), and we are the only producer, so we have exclusive access.
        unsafe { (*s.buf[tail & s.mask].get()).write(value); }
        s.tail.0.store(tail.wrapping_add(1), Ordering::Release); // publish the slot
        Ok(())
    }
}

impl<T> Consumer<T> {
    pub fn pop(&mut self) -> Option<T> {
        let s = &*self.shared;
        let head = s.head.0.load(Ordering::Relaxed);   // only we write `head`
        let tail = s.tail.0.load(Ordering::Acquire);   // pairs with producer's Release
        if head == tail {
            return None;
        }
        // SAFETY: head != tail, so slot `head & mask` was initialized and published
        // by the producer (Acquire above). We are the only consumer; after reading
        // we advance `head`, so the slot will not be read again before rewrite.
        let value = unsafe { (*s.buf[head & s.mask].get()).assume_init_read() };
        s.head.0.store(head.wrapping_add(1), Ordering::Release); // free the slot
        Some(value)
    }
}

impl<T> Drop for Shared<T> {
    fn drop(&mut self) {
        // Drop any elements still in flight so T's destructors run exactly once.
        let mut i = *self.head.0.get_mut();
        let tail = *self.tail.0.get_mut();
        while i != tail {
            // SAFETY: slots in [head, tail) are initialized; we have &mut self.
            unsafe { (*self.buf[i & self.mask].get()).assume_init_drop(); }
            i = i.wrapping_add(1);
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn roundtrip_and_full() {
        let (mut tx, mut rx) = channel::<u32>(4);
        for i in 0..4 { tx.push(i).unwrap(); }
        assert_eq!(tx.push(99), Err(99)); // full: value handed back
        for i in 0..4 { assert_eq!(rx.pop(), Some(i)); }
        assert_eq!(rx.pop(), None);
    }

    #[test]
    fn cross_thread_ordering() {
        let (mut tx, mut rx) = channel::<u64>(64);
        let h = std::thread::spawn(move || {
            let mut expect = 0u64;
            while expect < 100_000 {
                if let Some(v) = rx.pop() { assert_eq!(v, expect); expect += 1; }
            }
        });
        for i in 0..100_000u64 {
            let mut v = i;
            while let Err(back) = tx.push(v) { v = back; std::hint::spin_loop(); }
        }
        h.join().unwrap();
    }
}
```

**Cost model.** No syscalls, no locks, no allocation after construction; each operation is a handful of instructions plus cache-line transfers for the counters. Padding `head` and `tail` to separate cache lines prevents the two threads from invalidating each other's line on every update (false sharing). A common refinement caches the other side's counter locally and re-reads it only when the queue appears full/empty, reducing coherence traffic.

**Failure modes.** (1) *Busy-waiting* wastes a core; combine with `thread::yield_now`, `park`/`unpark`, or exponential backoff. (2) Memory ordering is subtle: do not weaken orderings without model checking (§6.5). (3) Capacity is fixed; sizing is an operational decision. (4) For multi-producer or multi-consumer needs use a vetted crate (`crossbeam-channel`, `crossbeam-queue`); an MPMC queue is substantially harder than the SPSC case.

---

### P16. Bounded Pipelines with Backpressure

**Intent.** Compose stages into a dataflow where a slow stage slows its producers rather than exhausting memory.

**Mechanism.** Connect stages with *bounded* channels. When a queue is full, `send` blocks, propagating demand upstream: **backpressure**. Termination propagates downstream: when a sender is dropped, the receiver's iterator ends, so shutdown is just ownership going out of scope.

```rust
use std::sync::mpsc::sync_channel;
use std::thread;

pub fn pipeline(inputs: Vec<String>) -> Vec<usize> {
    let (tx1, rx1) = sync_channel::<String>(64); // bounded: capacity 64
    let (tx2, rx2) = sync_channel::<usize>(64);

    let producer = thread::spawn(move || {
        for s in inputs {
            if tx1.send(s).is_err() { break; }   // downstream hung up: stop
        }
    }); // tx1 dropped here -> rx1 iteration ends

    let stage = thread::spawn(move || {
        for s in rx1 {
            if tx2.send(s.len()).is_err() { break; }
        }
    }); // tx2 dropped here -> rx2 iteration ends

    let out: Vec<usize> = rx2.iter().collect();
    producer.join().unwrap();
    stage.join().unwrap();
    out
}
```

**Design rules.** Size queues to absorb *jitter*, not sustained overload (a large queue only delays the failure and inflates latency). Decide per stage what "full" means: block (lossless), drop newest/oldest (lossy, for telemetry), or shed load with an error (for request/response systems). Instrument queue depth; it is the most informative single metric of a pipeline's health.

---

### 6.5 Memory Ordering: A Working Rule Set

C++11 introduced, and Rust adopted, a formal memory model (Boehm &amp; Adve, 2008) built on *happens-before* relations, extending the classical notion of sequential consistency (Lamport, 1979). Rust exposes five orderings for atomic operations:

| Ordering | Guarantee | Typical use |
| ------------------ | ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `Relaxed` | Atomicity only; no ordering with other memory operations | Counters, statistics, reading a variable only you write |
| `Acquire` (loads) | Later reads/writes in this thread cannot move before the load; sees all writes that preceded the matching `Release` | Consume a published value |
| `Release` (stores) | Earlier reads/writes cannot move after the store | Publish data written beforehand |
| `AcqRel` | Both, for read-modify-write operations | `fetch_sub` in reference-count drop, locks |
| `SeqCst` | One global total order over all `SeqCst` operations, plus acquire/release | Default when unsure; algorithms needing global agreement |

**Working rules.**

1. Start with `SeqCst`. Weaken only with a written argument naming the *pair* of operations that synchronize (e.g., "`Release` store at A pairs with `Acquire` load at B").
2. Data protected by an atomic flag is published with `Release` and consumed with `Acquire`; `Relaxed` on the flag is a data race on the data.
3. Prefer higher-level primitives (`Mutex`, channels, `Once`, `OnceLock`) unless profiling proves them inadequate.
4. **Model-check.** `loom` exhaustively explores interleavings of small concurrent tests. Use a conditional import so the same code runs under `std` normally and `loom` in tests:

```rust
#[cfg(loom)]
use loom::sync::atomic::{AtomicUsize, Ordering};
#[cfg(not(loom))]
use std::sync::atomic::{AtomicUsize, Ordering};
```

5. Run `cargo +nightly miri test` to detect data races and aliasing violations in the tests you can express single-process (§13).

### 6.6 A Note on Async

Asynchronous Rust (`async`/`await` with a runtime such as Tokio) multiplexes many tasks over few threads and suits I/O-bound workloads with large numbers of concurrent connections. The patterns above apply unchanged, with these additional rules: (1) never perform blocking calls or long CPU work on an async worker thread; offload with `spawn_blocking` or a dedicated thread pool; (2) do not hold a `std::sync::Mutex` guard across an `.await` (the future becomes `!Send`, and the lock may be held for an unbounded time); use a short critical section or an async-aware mutex; (3) treat every `.await` as a potential *cancellation point*, since dropping a future cancels it, and design operations to be cancellation-safe; (4) use bounded channels for backpressure exactly as in P16. Native `async fn` in traits is stable since Rust 1.75, which simplifies port/adapter designs (P19), though returned futures' `Send`-ness should be specified when a multi-threaded executor must spawn them.

---

## 7. Layer IV: System-Boundary Patterns

### P17. Safe Abstraction over Unsafe (the Unsafe Kernel)

**Intent.** Use `unsafe` where the compiler cannot verify an invariant, while exposing an API that is *sound*: no sequence of safe calls can cause undefined behavior.

**Background.** Empirical studies show `unsafe` is used for a small fraction of code and mostly for FFI, performance, and data-structure implementation (Evans et al., 2020; Astrauskas et al., 2020). The standard library itself is built this way: `Vec`, `Mutex`, and `Rc` are safe abstractions over unsafe kernels. RustBelt (Jung et al., 2018) formalizes the proof obligation: each such abstraction must be shown to preserve the type system's invariants.

**Mechanism: the soundness contract.**

1. Identify the **invariant** the unsafe code relies on (e.g., "`ptr` points to `len` initialized elements and is uniquely borrowed").
2. Make the invariant **private**: fields private, constructors validate, so safe code cannot break it.
3. Write a `// SAFETY:` comment at *every* `unsafe` block justifying why the invariant implies the operation's preconditions, and a `# Safety` section in the docs of every `unsafe fn`.
4. Keep `unsafe` blocks *as small as possible* and group them in one module (the "kernel") so reviewers audit a few hundred lines, not the codebase.
5. Make the compiler police the perimeter: `#![forbid(unsafe_code)]` in every crate that does not need it; `#![deny(unsafe_op_in_unsafe_fn)]` in those that do.

A canonical miniature (a reimplementation of the standard library's `split_at_mut`) shows the pattern: the borrow checker cannot prove that two sub-slices are disjoint, but we can.

```rust
use std::slice;

pub fn split_at_mut<T>(s: &mut [T], mid: usize) -> (&mut [T], &mut [T]) {
    let len = s.len();
    let ptr = s.as_mut_ptr();
    assert!(mid <= len, "mid out of bounds"); // establishes the precondition in *safe* code
    // SAFETY: `ptr` is valid for `len` elements (derived from a live &mut [T]).
    // The two ranges [0, mid) and [mid, len) are disjoint and in-bounds (asserted),
    // so the two returned &mut slices do not alias. Both borrow from `s`'s lifetime.
    unsafe {
        (
            slice::from_raw_parts_mut(ptr, mid),
            slice::from_raw_parts_mut(ptr.add(mid), len - mid),
        )
    }
}
```

**Additional hazards to design against.**

- **Panic safety (exception safety).** If a user-provided closure or `Clone`/`Drop` impl panics while your invariant is temporarily broken, unwinding must not expose a corrupted state. Restore invariants before calling foreign code, or use a guard (P8) that repairs state on drop.
- **Uninitialized memory.** Use `MaybeUninit<T>` (as in P15); never `mem::uninitialized` or `mem::zeroed` for types with validity requirements (references, `NonNull`, `bool`, enums).
- **Pinning.** Self-referential structures and futures require values that never move after a certain point; `Pin<P>` encodes this, and `unsafe` code constructing pinned projections must uphold the pinning contract (prefer `pin-project`).
- **Auto-trait impls.** `unsafe impl Send/Sync` are promises about the whole type; bound them on the type parameters (`T: Send`) as in P15.
- **Aliasing.** Creating a `&mut T` asserts uniqueness for its lifetime, even if never used; raw pointers (`*mut T`) do not make this assertion. Mixing them incorrectly is undefined behavior under Stacked/Tree Borrows (Jung et al., 2020; Villani et al., 2025) and is what Miri detects.

---

### P18. FFI Boundary: Opaque Handles and Panic Containment

**Intent.** Expose a Rust component to C (or other languages) or call C from Rust without letting foreign code violate Rust's invariants, or vice versa.

**Mechanism.** Treat the boundary as a *trust boundary* with a narrow, C-compatible surface:

- Use `#[repr(C)]` for any struct whose layout crosses the boundary; Rust's default layout is unspecified.
- Expose **opaque handles** (pointers to Rust-owned objects created with `Box::into_raw` and destroyed with `Box::from_raw`); foreign code never sees internals.
- Document ownership transfer at every function (who frees what, and with which function).
- Never let a panic unwind into foreign frames. Since Rust 1.81, unwinding out of an `extern "C"` function aborts; containing panics with `catch_unwind` and mapping them to error codes lets the caller recover.
- Return integer error codes (or an out-parameter) rather than Rust types.

```rust
use std::panic::{catch_unwind, AssertUnwindSafe};

pub struct Counter { value: u64 }

#[no_mangle]
pub extern "C" fn counter_new() -> *mut Counter {
    Box::into_raw(Box::new(Counter { value: 0 }))
}

/// # Safety
/// `ptr` must be null or a pointer returned by `counter_new` that has not been freed.
#[no_mangle]
pub unsafe extern "C" fn counter_free(ptr: *mut Counter) {
    if !ptr.is_null() {
        drop(Box::from_raw(ptr));
    }
}

/// Returns 0 on success, -1 on null pointer, -2 on overflow, -3 if a panic was caught.
///
/// # Safety
/// `ptr` must be null or a live pointer from `counter_new`, with no concurrent access.
#[no_mangle]
pub unsafe extern "C" fn counter_add(ptr: *mut Counter, n: u64) -> i32 {
    let Some(c) = ptr.as_mut() else { return -1 };
    catch_unwind(AssertUnwindSafe(|| match c.value.checked_add(n) {
        Some(v) => { c.value = v; 0 }
        None => -2,
    }))
    .unwrap_or(-3)
}
```

*Edition note.* In Rust 2024 the attribute is written `#[unsafe(no_mangle)]`, `extern` blocks are declared `unsafe extern`, and the `unsafe_op_in_unsafe_fn` lint warns by default, so the `unsafe` operations in the bodies above would each be wrapped in an explicit `unsafe { }` block with a `// SAFETY:` comment.

**Tooling.** Generate C headers with `cbindgen`; generate Rust bindings from C headers with `bindgen`. Wrap each raw binding in a safe Rust module (P17) so the rest of the codebase never touches the raw API. For Python, Node, and other ecosystems, `PyO3`, `napi-rs`, and similar crates apply the same pattern with language-specific glue.

---

## 8. Layer V: Architectural Patterns

Layers I–IV concern individual components. Scalability of a *codebase* (the ability for many contributors to change it without breaking each other, and for the build to remain fast) is governed by how components are connected.

### P19. Ports and Adapters via Generics (Static Dependency Injection)

**Intent.** Isolate domain logic from infrastructure (clocks, databases, networks, file systems) so the logic is testable in isolation and the infrastructure replaceable (Cockburn, 2005; Evans, 2003).

**Mechanism.** Define each external dependency as a **port**: a small trait expressed in domain terms. Concrete implementations are **adapters**. The domain service is *generic* over its ports, so dependency injection is resolved at compile time with no vtable and no container framework. Tests supply in-memory adapters.

```rust
use std::convert::Infallible;

// ---- Domain (no I/O, no framework dependencies) ----
pub struct Account;

#[derive(Clone, Debug)]
pub enum Event {
    Deposit { account: Id<Account>, amount: u64, at_ms: u64 },
    Withdraw { account: Id<Account>, amount: u64, at_ms: u64 },
}

// ---- Ports ----
pub trait Clock {
    fn now_ms(&self) -> u64;
}

pub trait Ledger {
    type Error: std::error::Error + 'static;
    /// Append an event; returns its sequence number.
    fn append(&mut self, event: Event) -> Result<u64, Self::Error>;
}

// ---- Domain service, generic over ports ----
pub struct Bank<L: Ledger, C: Clock> {
    ledger: L,
    clock: C,
}

impl<L: Ledger, C: Clock> Bank<L, C> {
    pub fn new(ledger: L, clock: C) -> Self { Bank { ledger, clock } }

    pub fn deposit(&mut self, account: Id<Account>, amount: u64) -> Result<u64, L::Error> {
        let at_ms = self.clock.now_ms();
        self.ledger.append(Event::Deposit { account, amount, at_ms })
    }
}

// ---- Test adapters (also usable as simple production fallbacks) ----
pub struct FixedClock(pub u64);
impl Clock for FixedClock {
    fn now_ms(&self) -> u64 { self.0 }
}

#[derive(Default)]
pub struct VecLedger(pub Vec<Event>);
impl Ledger for VecLedger {
    type Error = Infallible; // this adapter cannot fail
    fn append(&mut self, event: Event) -> Result<u64, Infallible> {
        self.0.push(event);
        Ok(self.0.len() as u64 - 1)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn deposit_records_event_with_injected_time() {
        let mut bank = Bank::new(VecLedger::default(), FixedClock(1_000));
        let seq = bank.deposit(Id::new(1), 50).unwrap();
        assert_eq!(seq, 0);
    }
}
```

**Why generics rather than** `Box<dyn Trait>`**?** The service is monomorphized for each adapter pair; calls inline; there is no allocation. Associated error types (`L::Error`) preserve precise error information instead of erasing it. Where the adapter must be selected at runtime (configuration, plugins), apply P9: wrap the generic core in a thin `dyn` facade at the application boundary.

**Rules of thumb.** Ports describe *what the domain needs*, not *what the technology offers* (`Ledger::append`, not `Postgres::execute`). Keep ports small (interface segregation). The domain crate must not depend on any adapter crate; the dependency arrow always points inward.

---

### P20. Crate-Graph Layering, Workspaces, and Feature Flags

**Intent.** Keep compile times, ownership boundaries, and the blast radius of changes under control as the codebase grows.

**Mechanism.** The crate is Rust's unit of compilation, visibility (`pub` vs `pub(crate)`), and versioning. Therefore the **crate graph is the architecture**, and the compiler enforces it: Cargo rejects dependency cycles between crates.

Guidelines:

1. **Layer crates by stability.** Foundational, rarely changing crates (types, errors) sit at the bottom; volatile ones (applications, adapters) at the top. Depend *downward only*.
2. **One responsibility per crate**, with a small public API. Hide the rest with `pub(crate)`; re-export a curated `prelude`.
3. **Quarantine** `unsafe` in dedicated kernel crates (P17) so the rest can `#![forbid(unsafe_code)]`.
4. **Parallel compilation.** Cargo compiles independent crates concurrently, so a wide, shallow graph builds faster than a deep chain; avoid one giant crate that every change recompiles.
5. **Feature flags are additive.** Cargo unifies features across the dependency graph, so a feature must only *add* capability; a feature that removes or changes behavior breaks consumers who did not enable it. Use features for optional adapters (`postgres`, `tracing`), and `cfg(target_*)` for platform differences.
6. **Workspace-wide policy.** Declare shared dependencies, lints, and profiles once in the workspace root:

```toml
# Cargo.toml (workspace root)
[workspace]
resolver = "2"
members = ["crates/*"]

[workspace.dependencies]
thiserror = "1"

[workspace.lints.rust]
unsafe_code = "forbid"           # inherited by crates declaring `[lints] workspace = true`
missing_docs = "warn"

[workspace.lints.clippy]
all = { level = "warn", priority = -1 }
unwrap_used = "warn"

[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
debug = 1                        # symbols for profilers
```

```toml
# crates/kernel/Cargo.toml  (the only crate permitted to use unsafe)
[package]
name = "kernel"
version = "0.1.0"
edition = "2021"

[lints.rust]
unsafe_code = "warn"             # own table: does NOT inherit the workspace "forbid"; audited by review
unsafe_op_in_unsafe_fn = "deny"
```

*(Crates that should follow the workspace policy declare* `[lints] workspace = true`*. A crate that sets its own* `[lints.rust]` *table, as the kernel does above, does not inherit the workspace table, so it must restate any lints it still wants. Note that a lint set to* `forbid` *inside the source of a crate cannot be relaxed later, so prefer setting levels in manifests.)*

---

## 9. Performance Engineering Methodology

Patterns provide *potential* performance; only measurement establishes *actual* performance. This section gives a methodology and a qualitative cost hierarchy. It deliberately provides no absolute timings, since these vary by hardware, compiler version, and workload.

### 9.1 The Qualitative Cost Hierarchy

From cheapest to most expensive (each step is typically *orders of magnitude* slower than the previous):

1. Register and L1-cache operations, arithmetic, predictable branches
2. L2/L3 cache hits
3. Main-memory access (cache miss), including cross-core cache-line transfers (contended atomics, false sharing)
4. Heap allocation and deallocation (allocator bookkeeping; potentially lock contention in the allocator)
5. Syscalls, context switches, contended locks that park threads
6. Page faults, disk and network I/O

Design implication: *minimize the number of times you cross to a more expensive level in a hot loop*. Contiguous data (P3, P4) moves work from level 3 to 2; zero-copy (P5) and arenas remove level 4; SPSC queues (P15) replace level 5 with level 3; batching amortizes all of them.

### 9.2 Measurement Discipline

1. **Establish a baseline** with a reproducible benchmark and fixed input *before* optimizing.
2. **Benchmark in release mode** (`cargo bench` or `cargo build --release`). Debug builds can be dramatically slower and misrepresent bottlenecks.
3. **Defeat dead-code elimination** with `std::hint::black_box` on inputs and outputs.
4. **Use statistics, not single runs.** `criterion` reports confidence intervals and detects regressions.
5. **Profile before guessing.** `perf` (Linux), Instruments (macOS), or `cargo flamegraph` show where time actually goes; `valgrind --tool=cachegrind/callgrind` and hardware counters reveal cache and branch behavior; `dhat` or a counting global allocator reveals allocation hot spots.
6. **Change one thing at a time**, re-measure, and keep the change only if the improvement exceeds the noise.

```rust
// benches/parse.rs  (with `criterion` as a dev-dependency)
use criterion::{black_box, criterion_group, criterion_main, Criterion};
use mycrate::parse;

fn bench_parse(c: &mut Criterion) {
    let mut input = b"FRM1".to_vec();
    input.extend_from_slice(&1024u32.to_le_bytes());
    input.extend(std::iter::repeat(0u8).take(1024));

    c.bench_function("parse_frame_1k", |b| b.iter(|| parse(black_box(&input))));
}

criterion_group!(benches, bench_parse);
criterion_main!(benches);
```

### 9.3 Concrete Tactics, Ranked by Typical Leverage

1. **Algorithm and data structure** (complexity class, locality) outweigh all micro-optimizations.
2. **Eliminate allocation in hot paths**: `Vec::with_capacity`, reuse buffers across iterations (`clear()` keeps capacity), borrow instead of clone, small-buffer types (P6), arenas (P3).
3. **Help the optimizer eliminate bounds checks**: iterate with iterators or `chunks_exact`, or slice once up front (`let s = &buf[..n];`) so the compiler can prove later indexing is in range; use `get_unchecked` only inside a proven-sound kernel (P17) and only if profiling shows the check matters.
4. **Avoid false sharing and contention**: pad per-thread/per-shard hot data (P14), partition rather than share.
5. **Batch across expensive boundaries** (syscalls, channel sends, vtable calls).
6. **Compiler settings**: `lto = "fat"` and `codegen-units = 1` often improve inlining across crates at the cost of build time; `panic = "abort"` shrinks code and removes unwinding paths but forfeits `catch_unwind` and panic isolation (do not use it with P18's panic containment or thread-panic recovery); `-C target-cpu=native` enables host-specific instructions but makes binaries non-portable.
7. **Allocator choice**: swapping the global allocator (`mimalloc`, `jemalloc`) can matter for allocation-heavy multi-threaded workloads; measure.

### 9.4 Correctness Is a Performance Prerequisite

Measure only code that is *correct*. A lock-free queue that occasionally loses an item is infinitely fast at the wrong answer. Pair every optimization with the verification steps in §13 (Miri, Loom, property tests).

---

## 10. Reference Architecture

This section composes the patterns into a project skeleton intended as a starting point: a high-throughput event-processing service with a clean domain core, an I/O edge, and an audited unsafe kernel.

### 10.1 Layering

```text
┌───────────────────────────────────────────────────────────┐
│  app (binary)       wiring, config, CLI, runtime          │  volatile
├───────────────────────────────────────────────────────────┤
│  adapters           disk/db/net implementations of ports  │
│  ffi (optional)     C ABI surface (P18)                   │
├───────────────────────────────────────────────────────────┤
│  engine             pipelines, shards, actors (P13–P16)   │
├───────────────────────────────────────────────────────────┤
│  domain             types, typestate, arenas, ports       │  stable
│                     (P1–P3, P7, P12, P19)  — no I/O       │
├───────────────────────────────────────────────────────────┤
│  kernel             unsafe primitives: SPSC ring, etc.    │  audited
│                     (P15, P17)                            │
└───────────────────────────────────────────────────────────┘
        dependencies point DOWNWARD only
```

```text
workspace/
├── Cargo.toml                 # [workspace], shared deps, lints, profiles (P20)
├── crates/
│   ├── kernel/                # unsafe lives here only; Miri + Loom tests
│   │   └── src/{lib.rs, spsc.rs}
│   ├── domain/                # #![forbid(unsafe_code)]; zero I/O deps
│   │   └── src/{lib.rs, ids.rs, arena.rs, errors.rs, ports.rs, model.rs}
│   ├── engine/                # depends on domain + kernel
│   │   └── src/{lib.rs, sharded.rs, pipeline.rs}
│   ├── adapters/              # implements ports; feature-gated backends
│   │   └── src/{lib.rs, file_ledger.rs, system_clock.rs}
│   ├── ffi/                   # cdylib; C ABI wrappers (P18)
│   └── app/                   # binary: composition root
│       └── src/main.rs
├── benches/                   # criterion benchmarks
└── fuzz/                      # cargo-fuzz targets for parsers (P5)
```

### 10.2 Composition Root

The **composition root** (`app`) is the only place that names concrete adapter types. Everything else is generic over ports. The following example wires together P14 (sharded state), P15 (SPSC queue), and the back-pressure discipline of P16 in a single process: one ingest thread feeds a worker over a lock-free queue, and the worker updates sharded state.

```rust
use std::sync::Arc;
use std::thread;

#[derive(Debug)]
enum Cmd {
    Add { key: u64, delta: u64 },
    Stop,
}

fn main() {
    // Kernel primitive (P15): one producer, one consumer, fixed capacity.
    let (mut tx, mut rx) = kernel::spsc::channel::<Cmd>(1024);

    // Engine state (P14): sharded, shared with readers via Arc.
    let state = Arc::new(engine::Sharded::<u64, u64>::new(16));

    let worker_state = Arc::clone(&state);
    let worker = thread::spawn(move || {
        let mut processed = 0usize;
        loop {
            match rx.pop() {
                Some(Cmd::Add { key, delta }) => {
                    worker_state.update(key, |v| *v += delta);
                    processed += 1;
                }
                Some(Cmd::Stop) => break,
                None => thread::yield_now(), // idle: cooperate (or park/unpark in production)
            }
        }
        processed
    });

    // Producer with backpressure: if the queue is full, retry rather than drop.
    let send = |tx: &mut kernel::spsc::Producer<Cmd>, mut cmd: Cmd| loop {
        match tx.push(cmd) {
            Ok(()) => break,
            Err(back) => { cmd = back; thread::yield_now(); }
        }
    };

    for i in 0..10_000u64 {
        send(&mut tx, Cmd::Add { key: i % 100, delta: 1 });
    }
    send(&mut tx, Cmd::Stop);

    let processed = worker.join().expect("worker panicked");
    assert_eq!(processed, 10_000);

    // Readers can inspect state concurrently with writers (read locks).
    let total: u64 = (0..100u64)
        .map(|k| state.with(&k, |v| v.copied().unwrap_or(0)))
        .sum();
    assert_eq!(total, 10_000);
}
```

### 10.3 What Each Pattern Contributes

| Concern | Pattern(s) | Property obtained |
| -------------------- | -------------------------- | ----------------------------------------- |
| Distinguish entities | P1 typed IDs | No ID mix-ups; zero cost |
| Valid states | P2 enums, P7 typestate | Illegal states/sequences do not compile |
| Entity storage | P3 arena, P4 SoA | Cache-friendly; no ownership cycles |
| Parsing | P5 zero-copy | No per-field allocation; lifetime-checked |
| Cleanup | P8 RAII | Deterministic, panic-safe release |
| Polymorphism | P9 static/dyn split | Zero-cost core, flexible edge |
| API evolution | P10 sealed/extension | Add methods without breaking |
| Errors | P12 layered | Precise in libs, ergonomic in apps |
| Scaling cores | P13 actor, P14 shards | Contention removed or divided |
| Low latency | P15 SPSC | Lock-free handoff |
| Overload | P16 bounded pipeline | Backpressure, bounded memory |
| Trust | P17 unsafe kernel, P18 FFI | Soundness confined and auditable |
| Testability | P19 ports/adapters | Deterministic tests, swappable I/O |
| Team scaling | P20 crate graph | Parallel builds; enforced boundaries |

---

## 11. Decision Matrix

| If you need… | Prefer | Consider instead | Avoid |
| ----------------------------------- | --------------------------------- | ------------------------------------------------------ | ------------------------------------------ |
| Distinct meaning for same primitive | P1 newtype / typed ID | Plain alias (`type`) if no safety goal | Passing bare `u64`s across APIs |
| Graph / tree with parent links | P3 arena + handles | `Rc<RefCell>`/`Weak` for small, single-threaded graphs | Raw pointers for convenience |
| Bulk numeric processing | P4 SoA, iterators | AoS if access is per-entity | Per-element `Box` |
| Parse untrusted bytes | P5 zero-copy + checked arithmetic | `nom`/`winnow` combinators | Pointer casts / `transmute` |
| Required call ordering | P7 typestate | Runtime state enum | Boolean flags + `assert!` |
| Closed set of variants | P2 enum | — | `dyn Trait` just to avoid `match` |
| Open set / plugins | P9 `dyn Trait` | Generics if set is known at build time | Giant enum edited by third parties |
| Public trait you may extend | P10 sealed | `#[non_exhaustive]` for enums | Exposing implementable traits accidentally |
| Fixed-size hot buffers | P11 const generics | `SmallVec` if size varies | `Vec` allocation per event |
| Mutable state, many threads | P13 actor / P14 shards | `Mutex<T>` if low contention | `Arc<Mutex<Everything>>` |
| Two-thread low-latency handoff | P15 SPSC | `crossbeam` channels | Hand-rolled MPMC |
| Overload safety | P16 bounded queues | Load shedding policy | Unbounded channels |
| Performance via `unsafe` | P17 kernel + proof + Miri | Safe code first; measure | Scattered `unsafe` for "speed" |
| Cross-language API | P18 opaque handles | `PyO3`/`napi-rs` for specific hosts | Exposing Rust layouts |
| Testable domain | P19 generics over ports | `dyn` ports at runtime-selected seams | Global singletons |
| Large codebase | P20 layered crates | Single crate while small | Deep, tangled crate chains |

---

## 12. Anti-Patterns

| Anti-pattern | Symptom | Why it harms | Remedy |
| ------------------------------------------ | ---------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------- |
| `Rc<RefCell<T>>` everywhere | Runtime `BorrowMutError` panics; cycles leak | Moves borrow checking to runtime, hides ownership | Redesign ownership as a tree; use arena + handles (P3) |
| `.clone()` to silence the borrow checker | Hot-path allocations; stale copies | Masks a design problem; costs time and memory | Borrow, restructure, split the struct, pass indices |
| `Arc<Mutex<State>>` as the architecture | Throughput flat or falling as cores increase | Serializes all work; coherence traffic | Actor (P13), sharding (P14), immutable snapshots |
| Premature `dyn` | Allocation and indirect calls in inner loops | Prevents inlining | Generics inside, `dyn` at seams (P9) |
| Over-generic signatures | Multi-line `where` clauses, unreadable errors, slow builds | Compile time and cognitive load | Concrete types in non-hot code; type aliases; trait objects at boundaries |
| Typestate for everything | State-parameter explosion | Complexity exceeds benefit | Reserve for protocols where misuse is costly |
| `unwrap()`/`expect()` in library paths | Panics from environmental failure | Turns recoverable errors into crashes | Return `Result` (P12); panic only on violated invariants |
| `unsafe` "for speed" without profiling | Subtle UB, no measurable gain | Loss of the safety guarantee for nothing | Measure first; encapsulate (P17); verify with Miri |
| Unbounded queues | Memory growth, rising latency under load | No backpressure | Bounded channels (P16) |
| Holding locks across `.await` or callbacks | Deadlocks, `!Send` futures | Unbounded hold times | Narrow critical sections; copy out, then call |
| `Relaxed` ordering by guesswork | Rare, unreproducible bugs | Missing happens-before | Start `SeqCst`; justify weakening; use Loom (§6.5) |
| Global mutable `static mut` | UB under concurrency; hidden coupling | Unsound by construction | `OnceLock`, `Atomic*`, pass dependencies explicitly (P19) |
| Stringly-typed domain | Typos survive to runtime | No compile-time checking | Enums, newtypes (P1, P2) |
| Giant monolithic crate | Slow incremental builds; weak boundaries | Everything recompiles; no privacy between modules | Split by layer (P20) |
| Feature flags that remove behavior | "Works on my machine" feature unification bugs | Non-additive features break consumers | Additive features only (P20) |

---

## 13. Verification Checklist

A pattern is only as trustworthy as the evidence behind its implementation. Use this checklist as a release gate.

**Static analysis and policy**

- [ ] `cargo fmt --check`
- [ ] `cargo clippy --all-targets --all-features -- -D warnings`
- [ ] `#![forbid(unsafe_code)]` in every crate except the kernel (P20)
- [ ] `#![deny(unsafe_op_in_unsafe_fn)]` and a `// SAFETY:` comment on every `unsafe` block (P17)
- [ ] `cargo deny check` and `cargo audit` for licenses, advisories, and duplicate dependencies
- [ ] `cargo semver-checks` for library crates before publishing

**Dynamic verification**

- [ ] Unit and property tests (`proptest`/`quickcheck`) for invariants: arena handle validity, parser round-trips, error mapping
- [ ] `cargo +nightly miri test` on the kernel crate: detects undefined behavior, aliasing violations, uninitialized reads, and some data races
- [ ] `loom` model tests for every lock-free structure and every non-trivial use of atomics (§6.5)
- [ ] Sanitizers on nightly (`-Zsanitizer=thread` / `address`) for integration tests and FFI code
- [ ] `cargo fuzz` targets for every parser of untrusted input (P5); keep a regression corpus
- [ ] Stress tests: many threads, long durations, random scheduling jitter

**Performance**

- [ ] Criterion benchmarks with stored baselines in CI; flag regressions beyond noise
- [ ] Flamegraph or `perf` profile of the representative workload reviewed before and after each optimization
- [ ] Allocation counts measured on hot paths
- [ ] Queue-depth and latency metrics exported in production (P16)

**Design review questions**

1. For each piece of shared state, which of the four ownership topologies applies (§6.1)?
2. For each `unsafe` block, which invariant does it rely on, and who enforces it?
3. For each `pub` item, can it be `pub(crate)`?
4. For each `dyn Trait`, is it at a genuine seam?
5. For each channel, what is the bound, and what happens when it is full?
6. For each lock, what is its position in the global lock order?

---

## 14. Threats to Validity

- **Absence of empirical benchmarks.** This paper characterizes costs qualitatively and structurally. Quantitative claims (speedups from SoA, SPSC vs. mutex-guarded queues, shard counts) are hardware- and workload-dependent and must be established by the reader using §9. No performance numbers are asserted here, by design.
- **Illustrative code.** All Rust samples in P1–P16 and P18–P19 and the composition root of §10.2 were assembled into a scratch crate, compiled with `rustc 1.75.0`, and exercised by unit and smoke tests (including a two-thread SPSC ordering test); the fragments that depend on external crates (`thiserror`, `criterion`, `loom`) or that are manifest/shell snippets were reviewed but not executed. **Miri and Loom were not run**, so the unsafe kernels (P15, P17, P18) carry only informal `SAFETY` arguments plus testing. Implementations are pedagogical and minimal. They are intended to show mechanism, not to replace hardened, widely-reviewed crates (`slotmap`, `dashmap`, `crossbeam`, `tokio`). Unsafe code in particular (P15, P17, P18) should be validated with Miri and Loom in your environment before reliance.
- **Bibliographic accuracy.** References were assembled from recall without a live database lookup. Titles, authors, venues, and years are believed correct, but verify details such as page ranges and article numbers (via DOI, DBLP, or the publisher) before citing this paper formally.
- **Selection bias.** The catalog reflects patterns prominent in systems-oriented Rust practice and literature; domains such as embedded `no_std`, GPU computing, and WebAssembly impose additional constraints not covered here (though P1–P8, P11, P17 transfer directly to `no_std`).
- **Language evolution.** Rust evolves quickly. Items such as native `async fn` in traits, let-else, const generics expressions, the `unsafe` attribute syntax of edition 2024, and the aliasing model under Tree Borrows are in flux or recently stabilized; verify against the release notes of your toolchain.
- **Soundness is not proven here.** Informal `SAFETY` arguments are not machine-checked proofs. For safety-critical kernels consider formal verification tools in the Rust ecosystem (e.g., Kani, Prusti, Creusot) in addition to testing.

---

## 15. Conclusion

Rust changes the nature of design patterns. Where classical patterns manage *object collaboration* in an environment of unconstrained aliasing, the patterns presented here manage **ownership, protocol, and trust**. Three principles recur across the five layers:

1. **Encode invariants in types.** Typed IDs, enums, and typestate transform runtime bugs into compile-time errors at zero runtime cost (P1, P2, P7, P11).
2. **Choose an ownership topology deliberately.** Whether state is transferred, partitioned, shared immutably, or shared mutably determines both correctness and scalability; shifting state from shared-mutable toward transfer and partition is the principal lever for multicore scaling (P3, P13, P14, P15, P16).
3. **Confine trust.** `unsafe` code is permissible and necessary, but only as a small, documented, mechanically-checked kernel behind a sound safe interface (P17, P18), with the crate graph enforcing the perimeter (P20).

Applied together, as in the reference architecture of §10, these principles yield systems whose performance characteristics are visible in their structure and whose correctness properties are largely enforced by the compiler rather than by convention. The patterns are starting points: the reader is encouraged to adapt them, to measure, and to let the compiler's objections guide the design rather than frustrate it.

**Suggested learning path for project builders:** (1) P1, P2, P12 to shape your domain; (2) P7, P8, P19 to shape your APIs and tests; (3) P3, P4, P5 for data performance; (4) P13, P14, P16 for concurrency; (5) P15, P17, P18 only when profiling and requirements demand it.

---

## 16. References

**Foundational language and semantics**

- Jung, R., Jourdan, J.-H., Krebbers, R., &amp; Dreyer, D. (2018). RustBelt: Securing the foundations of the Rust programming language. *Proceedings of the ACM on Programming Languages, 2*(POPL), Article 66.
- Jung, R., Dang, H.-H., Kang, J., &amp; Dreyer, D. (2020). Stacked Borrows: An aliasing model for Rust. *Proceedings of the ACM on Programming Languages, 4*(POPL), Article 41.
- Villani, N., Hostert, J., Dreyer, D., &amp; Jung, R. (2025). Tree Borrows. *Proceedings of the ACM on Programming Languages* (PLDI 2025).
- Matsakis, N. D., &amp; Klock, F. S. (2014). The Rust language. *ACM SIGAda Ada Letters, 34*(3), 103–104.
- Weiss, A., Patterson, D., Matsakis, N. D., &amp; Ahmed, A. (2019). Oxide: The essence of Rust. *arXiv:1903.00982*.
- Strom, R. E., &amp; Yemini, S. (1986). Typestate: A programming language concept for enhancing software reliability. *IEEE Transactions on Software Engineering, SE-12*(1), 157–171.
- Stroustrup, B. (1994). *The Design and Evolution of C++*. Addison-Wesley.

**Unsafe code in practice**

- Evans, A. N., Campbell, B., &amp; Soffa, M. L. (2020). Is Rust used safely by software developers? *Proceedings of the 42nd International Conference on Software Engineering (ICSE)*, 246–257.
- Astrauskas, V., Matheja, C., Poli, F., Müller, P., &amp; Summers, A. J. (2020). How do programmers use unsafe Rust? *Proceedings of the ACM on Programming Languages, 4*(OOPSLA), Article 136.

**Concurrency and memory models**

- Lamport, L. (1979). How to make a multiprocessor computer that correctly executes multiprocess programs. *IEEE Transactions on Computers, C-28*(9), 690–691.
- Boehm, H.-J., &amp; Adve, S. V. (2008). Foundations of the C++ concurrency memory model. *Proceedings of PLDI '08*, 68–78.
- Herlihy, M., &amp; Shavit, N. (2008). *The Art of Multiprocessor Programming*. Morgan Kaufmann.
- Hewitt, C., Bishop, P., &amp; Steiger, R. (1973). A universal modular ACTOR formalism for artificial intelligence. *Proceedings of IJCAI-73*, 235–245.
- Hoare, C. A. R. (1978). Communicating sequential processes. *Communications of the ACM, 21*(8), 666–677.
- Amdahl, G. M. (1967). Validity of the single processor approach to achieving large scale computing capabilities. *AFIPS Spring Joint Computer Conference*, 483–485.
- Gunther, N. J. (2007). *Guerrilla Capacity Planning*. Springer.

**Design and architecture**

- Gamma, E., Helm, R., Johnson, R., &amp; Vlissides, J. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley.
- Evans, E. (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley.
- Cockburn, A. (2005). Hexagonal architecture (ports and adapters). [https://alistair.cockburn.us/hexagonal-architecture/](https://alistair.cockburn.us/hexagonal-architecture/)
- Nystrom, R. (2014). *Game Programming Patterns*. Genever Benning.

**Rust community references (living documents)**

- Klabnik, S., &amp; Nichols, C. *The Rust Programming Language*. [https://doc.rust-lang.org/book/](https://doc.rust-lang.org/book/)
- *The Rustonomicon: The Dark Arts of Unsafe Rust*. [https://doc.rust-lang.org/nomicon/](https://doc.rust-lang.org/nomicon/)
- *The Rust Reference*. [https://doc.rust-lang.org/reference/](https://doc.rust-lang.org/reference/)
- *Rust API Guidelines*. [https://rust-lang.github.io/api-guidelines/](https://rust-lang.github.io/api-guidelines/)
- *The Cargo Book*. [https://doc.rust-lang.org/cargo/](https://doc.rust-lang.org/cargo/)
- *Rust Design Patterns* (community book). [https://rust-unofficial.github.io/patterns/](https://rust-unofficial.github.io/patterns/)
- *Miri*, an interpreter for Rust's mid-level IR. [https://github.com/rust-lang/miri](https://github.com/rust-lang/miri)
- *Loom*, a concurrency permutation tester. [https://github.com/tokio-rs/loom](https://github.com/tokio-rs/loom)
- *Criterion.rs*, statistics-driven benchmarking. [https://github.com/bheisler/criterion.rs](https://github.com/bheisler/criterion.rs)

---

*Document status: v1.0. Code samples target stable Rust and are illustrative; verify with your toolchain, Miri, and Loom before production use.*
