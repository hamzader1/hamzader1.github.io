---
title: "Single Instruction, Many Lanes: SIMD Programming in Rust from Scalar Code to Intrinsics and Runtime Dispatch"
pubDate: 2026-12-14
tags: [rust, systems]
draft: false
author: "Hamza"
---


# Single Instruction, Many Lanes: SIMD Programming in Rust from Scalar Code to Intrinsics and Runtime Dispatch

**Abstract.** Programmers encountering Single Instruction, Multiple Data (SIMD) computation in Rust face three different interfaces that share one hardware mechanism: compiler autovectorization of ordinary scalar loops, the portable vector types of `std::simd` (for example `f32x8`), and architecture-specific intrinsics exposed through `std::arch`. Confusing these layers produces code that is either unnecessarily unsafe or unexpectedly scalar. This paper explains the stack from first principles for a reader who has never written vector code. It defines lanes, vector registers, masks, and horizontal reductions; shows how to load, compute, blend, reduce, and handle a scalar remainder; and separates compile-time feature flags from runtime CPU detection. Every Rust example that targets the host was compiled and executed on an Apple M1 Pro (aarch64, NEON baseline) with Rust 1.100.0 stable and 1.100.0-nightly (2026-09-12); the x86-64 example was cross-checked for compilation only. The principal conclusion is that SIMD in Rust is best understood as a contract stack: scalar code gives LLVM permission to vectorize, portable types require it, and intrinsics name exact instructions under unsafe, `target_feature`-gated contracts — and each step trades portability and floating-point reproducibility for control.

**Keywords:** SIMD, Rust, autovectorization, `std::simd`, intrinsics, NEON, AVX2, runtime dispatch, floating-point reassociation

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Foundations](#2-foundations)
3. [Taxonomy and Entry Template](#3-taxonomy-and-entry-template)
4. [E1. Autovectorization: Let LLVM Vectorize Scalar Code First](#4-e1-autovectorization-let-llvm-vectorize-scalar-code-first)
5. [E2. Portable Vectors:](#5-e2-portable-vectors-f32x8-and-friends) `f32x8` [and Friends](#5-e2-portable-vectors-f32x8-and-friends)
6. [E3. Loading, Storing, and the Remainder](#6-e3-loading-storing-and-the-remainder)
7. [E4. Arithmetic, FMA, and Horizontal Reductions](#7-e4-arithmetic-fma-and-horizontal-reductions)
8. [E5. Masks, Comparisons, Select, and Clamp](#8-e5-masks-comparisons-select-and-clamp)
9. [E6. NEON Intrinsics on AArch64 (Stable)](#9-e6-neon-intrinsics-on-aarch64-stable)
10. [E7. x86 SSE/AVX Intrinsics and](#10-e7-x86-sseavx-intrinsics-and-target_feature) `#[target_feature]`
11. [E8. Compile-Time Flags vs Runtime Dispatch](#11-e8-compile-time-flags-vs-runtime-dispatch)
12. [E9. Deeper System Engineering: Alignment, Bandwidth, Gather/Scatter, SVE and AVX-512](#12-e9-deeper-system-engineering-alignment-bandwidth-gatherscatter-sve-and-avx-512)
13. [Measurement Methodology](#13-measurement-methodology)
14. [Synthesis: A Production Dot Product in Three Layers](#14-synthesis-a-production-dot-product-in-three-layers)
15. [Decision Matrix](#15-decision-matrix)
16. [Anti-Patterns](#16-anti-patterns)
17. [Verification Checklist](#17-verification-checklist)
18. [Threats to Validity](#18-threats-to-validity)
19. [Conclusion](#19-conclusion)
20. [References](#20-references)

---

## 1. Introduction

### 1.1 Motivation

A scalar program executes one operation on one value at a time: load `a[i]`, load `b[i]`, multiply, add, store. A loop over one million elements therefore performs on the order of one million iterations of that sequence, subject to pipelining and out-of-order execution but bounded by the scalar datapath.

Modern processors also provide **vector registers** — wide registers that hold several values side by side — and **vector instructions** that apply one operation to every element in the register simultaneously. The elements inside a vector are called **lanes**. A 256-bit register holding 32-bit floats has eight lanes; one multiply instruction then performs eight multiplications. This organisation is **Single Instruction, Multiple Data (SIMD)** in Flynn's (1972) taxonomy: one instruction stream, multiple data elements per instruction.

Rust exposes this hardware at three levels that a beginner easily conflates:

1. Ordinary scalar Rust that the LLVM compiler autovectorizes (section 4);
2. Portable vector types such as `f32x8` in `std::simd`, which spell out lanes in the source (section 5);
3. Architecture intrinsics in `std::arch`, which name exact hardware instructions and are `unsafe` (sections 9–10).

Writing intrinsics when autovectorization suffices forfeits portability and safety for no benefit. Writing scalar code when the compiler cannot prove the loop vectorizable forfeits speed. The engineering skill is therefore not a single API but the judgement of which layer to use, plus an understanding of the contracts — feature flags, alignment, masks, and floating-point semantics — that make each layer sound.

### 1.2 Research Questions

- **RQ1.** What mental model, defined from first principles, predicts when vector code will be faster and when it will not?
- **RQ2.** How do Rust's three SIMD layers differ in syntax, safety, portability, and control?
- **RQ3.** What do types such as `f32x8`, `i16x8`, and `mask32x8` mean, and how are loads, stores, arithmetic, masking, and reductions expressed with them?
- **RQ4.** Which deeper system concerns — alignment, memory bandwidth, gather/scatter, variable-length vectors (SVE/SVE2), masked vectors (AVX-512), and runtime dispatch — decide whether correct vector code is also fast and safe on real machines?

### 1.3 Contributions

1. A first-principles foundation (section 2) that maps each hardware concept to its consequence in Rust code.
2. A nine-entry catalog (E1–E9, sections 4–12) in which every entry follows one template — intent, problem, mechanism, implementation, cost model, failure modes — so the layers can be compared dimension by dimension.
3. Verified, minimal, runnable examples for each layer (section 1.4 states exactly what was executed, on what, and what was only compile-checked).
4. A decision matrix, an anti-pattern table, and a verification checklist that convert the catalog into a working procedure (sections 15–17).

### 1.4 Scope and Assumptions

The reader is assumed to write ordinary Rust (functions, slices, iterators, `cargo run --release`) but never to have written vector code. No prior knowledge of assembly is assumed; assembly is mentioned only where it explains a contract.

All host examples were compiled and run on an Apple M1 Pro (`aarch64-apple-darwin`, NEON present at compile time and at run time) with `rustc 1.100.0` (stable, commit `0ef1bc386`, 2026-11-09) and `rustc 1.100.0-nightly` (commit `809936eac`, 2026-09-12), release profile with `opt-level = 3` unless stated otherwise. Two facts established by direct experiment shape the paper:

- On stable 1.100.0, `use std::simd::f32x8;` is rejected with `use of unstable library feature portable_simd` (tracking issue rust-lang/rust#86656). The same code compiles on nightly with `#![feature(portable_simd)]`.
- On stable 1.100.0, `std::arch::aarch64` NEON intrinsics compile and run, and the corresponding x86-64 AVX2 example (section 10) was verified with `cargo check --target x86_64-unknown-linux-gnu` but **not executed**, because no x86-64 host was available. It is labelled as compile-checked wherever it appears.

Quantitative claims are limited to one informal timing experiment reported in section 13. No benchmark result is presented as a general speedup figure; section 13 explains what a trustworthy measurement would require.

---

## 2. Foundations

### 2.1 Scalars, lanes, and register width

A **scalar** value occupies one register lane. A **vector value** occupies several lanes of one wide register and is manipulated as a whole. The number of lanes follows from arithmetic, not from the programming language:

```
lanes = register_bits / element_bits
```

A 128-bit [NEON](/attachments/single-instruction-many-lanes-simd-programming-in-rust-from-scalar-code-to-intrinsics-and-runtime-dispatch/notes/NEON.md) register with 32-bit floats gives `128 / 32 = 4` lanes (`f32x4`); with 8-bit integers it gives 16 lanes (`u8x16`). A 256-bit [AVX](/attachments/single-instruction-many-lanes-simd-programming-in-rust-from-scalar-code-to-intrinsics-and-runtime-dispatch/notes/AVX.md) register with 32-bit floats gives 8 lanes (`f32x8`); a 512-bit AVX-512 register gives 16 lanes (`f32x16`). Hennessy and Patterson (2019) give the architectural background for SIMD organisations and register files.

Two consequences follow immediately. [First, the same source type denotes different hardware widths on different machines: f32x8 is exactly one AVX register on a machine with AVX, but two NEON registers on AArch64](/attachments/single-instruction-many-lanes-simd-programming-in-rust-from-scalar-code-to-intrinsics-and-runtime-dispatch/why/Why%20f32x8%20needs%20two%20registers%20on%20NEON.md).

Portable types guarantee the *semantics* (eight lanes), not the register count. Second, narrower elements pack more lanes: any claim that a kernel "got 8× faster from SIMD" must state the element width, <u>because 8-bit and 64-bit elements differ by a factor of eight in lanes per register.</u>

### 2.2 The loop that vectorizes

Vectorization is profitable when a loop body is a pure, element-wise function of positions with no cross-iteration dependency: each output element depends only on the input elements at the same index. Loops of the form `out[i] = a[i] * b[i] + c[i]`, element-wise clamping, and scaling all have this shape. Loops with a carried dependency, such as a prefix sum where `out[i]` depends on `out[i-1]`, do not vectorize in the same direct way and require a scan algorithm or a horizontal reduction (section 7).

### 2.3 Memory bandwidth is the ceiling

A vector instruction can process eight floats per cycle only if the data arrives. For streaming kernels that touch each element once (element-wise multiply, clamp, copy-like transforms), performance is bounded by memory bandwidth, not arithmetic throughput: once the working set exceeds cache, the processor waits on DRAM. The roofline model (Williams et al., 2009) formalises this as the minimum of a compute roof and a bandwidth roof. The practical consequence is a prediction rule used throughout sections 4–12: if a scalar loop is already bandwidth-saturated, vectorizing it changes little; if the data fit in cache and the loop is compute-bound, vectorization can approach the lane-count factor. Section 13 returns to measuring which regime a given kernel is in.

### 2.4 Floating-point arithmetic is not associative

IEEE 754 floating-point addition rounds after each operation (IEEE, 2019; Goldberg, 1991; Muller et al., 2018). Therefore `(a + b) + c` and `a + (b + c)` can differ, and a parallel reduction that sums partial accumulators in a different order than a sequential loop can produce a different result — not a bug, but a different rounding. Vector code almost always reorders summation: eight partial sums are accumulated in lanes and combined at the end. Section 7 shows the measured consequence. A fused multiply-add (**FMA**), which computes `a * b + c` with a single rounding, improves accuracy relative to separate multiply and add while changing results again. Any test for vector floating-point code must therefore use a tolerance, not bitwise equality, unless the algorithm is element-wise (where each lane is independent and results match scalar exactly).

### 2.5 Summary table

| Mechanism | Guarantee / property | Design pressure in Rust |
| -------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Wide vector register | One instruction, many lanes | Lane count = register bits / element bits; portable types may span registers |
| Element-wise loop | No cross-iteration dependency | The shape LLVM can autovectorize; the shape to write explicitly otherwise |
| Memory bandwidth | Data arrival bounds streaming kernels | Measure working-set regime before optimizing; vectorize compute-bound kernels first |
| FP non-associativity | Reordered sums round differently | Tolerances in tests; FMA changes results deliberately |
| Feature-gated instructions | illegal instruction if executed on a CPU without the feature | `#[target_feature(enable = "...")]` + runtime detection before the call (section 11) |

---

## 3. Taxonomy and Entry Template

### 3.1 Taxonomy

| Layer | Interface | Safety | Portability | Control | Entries |
| ----- | --------------------------------------------------------------------------------- | ---------------------------- | --------------------------------------- | ----------------------------------- | --------------- |
| L0 | Scalar Rust, autovectorized by LLVM | Safe | Full | Indirect (via loop shape and flags) | E1 |
| L1 | `std::simd` portable types (`f32x8`, …), nightly | Safe | Source-portable; width varies by target | Lane-level | E2–E5 |
| L2 | `std::arch` intrinsics (NEON, SSE/AVX) | `unsafe` functions | One architecture family | Instruction-level | E6–E7 |
| L2.5 | Crates such as `wide` | Mostly safe wrappers over L2 | Source-portable | Lane-level, stable toolchain | Discussed in E2 |
| — | Dispatch and systems concerns (alignment, bandwidth, [SVE](/attachments/single-instruction-many-lanes-simd-programming-in-rust-from-scalar-code-to-intrinsics-and-runtime-dispatch/notes/SVE.md)/AVX-512) | Mixed | — | — | E8–E9 |

### 3.2 Entry template

Every entry in sections 4–12 follows the same fields: **Intent**, **Problem**, **Mechanism**, **Implementation**, **Cost model**, and **Failure modes**. The uniformity is deliberate: after three entries the reader can locate the trade-offs of the fourth without re-reading the paper.

---

## 4. E1. Autovectorization: Let LLVM Vectorize Scalar Code First

**Intent.** Obtain vector performance with no vector types, no `unsafe`, and full portability, whenever the compiler can prove the loop vectorizable.

**Problem.** Beginners reach for intrinsics first and inherit unsafe contracts and single-architecture code for loops the compiler would have vectorized anyway.

**Mechanism.** LLVM's loop vectorizer rewrites a counted loop with independent iterations into widened vector operations plus a scalar remainder, under the aliasing and dependence facts it can prove. Rust's iterator and slice idioms (`iter().zip(...)`, `iter_mut()`) communicate exactly the facts LLVM needs: lengths, no overlap between distinct slices, and element-wise independence. Compilation with optimisation (`--release`) is required; debug builds do not vectorize meaningfully.

**Implementation.** The following scalar kernels were compiled and run (stable, release). The dot product uses iterator combinators; the in-place transforms use `iter_mut()`:

```rust
fn dot_scalar(a: &[f32], b: &[f32]) -> f32 {
    a.iter().zip(b).map(|(x, y)| x * y).sum()
}

fn scale_inplace(v: &mut [f32]) {
    for x in v.iter_mut() {
        *x = *x * 2.0 + 1.0;
    }
}

fn clamp_inplace(v: &mut [f32]) {
    for x in v.iter_mut() {
        *x = x.clamp(0.0, 10.0);
    }
}
```

Element-wise loops of this shape are the primary autovectorization target. Two flags widen what LLVM may emit: `-C target-cpu=native` (or `-C target-feature=+avx2`

etc.) tells the compiler the binary will run only on a CPU with those features, enabling wider registers; `RUSTFLAGS="-C target-cpu=native" cargo run --release` is the standard local-experiment form. The cost is portability: the binary may contain instructions that fault on an older CPU, so `target-cpu=native` is for local builds and benchmarks, not for distributed binaries (see E8 for the dispatch alternative).

**Cost model.** Zero source cost; the cost is paid in compile-time analysis and in the risk that LLVM declines to vectorize. The failure is silent: the program remains correct and merely runs scalar. Detection requires inspecting generated assembly (for example `cargo rustc --release -- --emit asm`, or a disassembler) or timing against a known vector kernel.

**Failure modes.**

(i) Pointer aliasing the compiler cannot rule out — mitigated by slices and iterators, which carry lengths and non-overlap information.

(ii) Early exits, data-dependent branches per element, or function calls in the loop body that block widening.

(iii) Floating-point reductions: `.sum()` over floats involves reassociation; LLVM will not freely reorder floating-point summation without permission, so a scalar reduction may stay scalar even when the surrounding loop vectorizes. This is the most common reason to move from [E1](#4-e1-autovectorization-let-llvm-vectorize-scalar-code-first) to [E2](#5-e2-portable-vectors-f32x8-and-friends).

(iv) Building in debug profile, where no vectorization should be expected.

---

## 5. E2. Portable Vectors: `f32x8` and Friends

**Intent.** Spell lanes in the source so vectorization is guaranteed by construction, in safe code, portable across architectures.

**Problem.** E1 fails silently for reductions and for loops whose shape LLVM cannot prove. Explicit vectors remove the guesswork.

**Mechanism.** The nightly `std::simd` module (tracking issue #86656) provides `Simd<T, N>`, a vector of `N` lanes of element type `T`, with spelling aliases `element_type × lanes`:

| Alias | `Simd<T, N>` | Bytes | Natural register |
| -------- | --------------- | ----- | -------------------------------------------------------------------------------------------------------- |
| `f32x4` | `Simd<f32, 4>` | 16 | NEON / SSE (128-bit) |
| `f32x8` | `Simd<f32, 8>` | 32 | AVX (256-bit); [two NEON registers on AArch64](/attachments/single-instruction-many-lanes-simd-programming-in-rust-from-scalar-code-to-intrinsics-and-runtime-dispatch/why/Why%20f32x8%20needs%20two%20registers%20on%20NEON.md) |
| `f64x4` | `Simd<f64, 4>` | 32 | AVX (256-bit) |
| `i16x8` | `Simd<i16, 8>` | 16 | NEON / SSE |
| `i32x16` | `Simd<i32, 16>` | 64 | AVX-512 (512-bit); multiple registers elsewhere |
| `u8x32` | `Simd<u8, 32>` | 32 | AVX |

The byte sizes in this table were printed by a verified program (`size_of::<f32x8>() == 32`, `size_of::<i16x8>() == 16`, `size_of::<u8x32>() == 32` on the host). The naming rule is the whole lesson of RQ3: **the suffix after** `x` **is a lane count, not a width in bits**. `f32x8` means eight 32-bit lanes. Masks follow the same pattern with the element type recorded: `mask32x8` is a vector of eight boolean lanes corresponding to `f32x8` elements (section 8).

Three construction forms cover beginner needs (verified):

```rust
#![feature(portable_simd)] // nightly only; stable 1.100.0 rejects std::simd

use std::simd::f32x8;
use std::simd::prelude::*; // SimdFloat, SimdPartialOrd, ... trait methods

let from_array = f32x8::from_array([1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0]);
let splat = f32x8::splat(2.0); // every lane = 2.0 ("broadcast")
let from_slice = f32x8::from_slice(&data[0..8]); // panics if fewer than 8 remain; see E3
let back: [f32; 8] = from_array.to_array(); // escape hatch to ordinary arrays
```

[Operators + - \* / (and integer %, bitwise ops) act lane-wise on Simd values exactly as on scalars](/attachments/single-instruction-many-lanes-simd-programming-in-rust-from-scalar-code-to-intrinsics-and-runtime-dispatch/why/How%20operators%20%2B%20-%20%28and%20integer%20%25%2C%20bitwise%20ops%29%20act%20lane-wise%20on%20Simd%20values%20exactly%20as%20on%20scalars.md).

`splat` is the broadcast operation: one scalar becomes all lanes. The prelude import matters: reduction and comparison methods live on traits (`SimdFloat`, `SimdPartialOrd`, `StdFloat` for `sqrt`/`mul_add`).

**Implementation status on the verified toolchain.** On nightly 1.100.0 the API names used below are `simd_lt`, `simd_clamp`, `reduce_sum`, `reduce_max`, `abs`, and (with `use std::simd::StdFloat;`) `sqrt` and `mul_add`. Earlier portable-SIMD documentation used `lanes_lt` and `clamp`; the renaming is itself evidence for the failure mode noted next.

**Cost model.** The type system guarantees lane semantics; LLVM lowers each operation to one or more hardware vector instructions. A type wider than the hardware register (for example `f32x8` on NEON) is lowered to multiple instructions, correct, sometimes still faster than scalar, but not the one-instruction ideal.

> Choosing the lane count to match the deployment target's register width (`f32x4` for NEON/[SSE](/attachments/single-instruction-many-lanes-simd-programming-in-rust-from-scalar-code-to-intrinsics-and-runtime-dispatch/notes/SSE.md) baselines, `f32x8` for AVX2) is a tuning decision, not a correctness one.

Because the API is unstable, adopting `std::simd` implies tracking nightly renaming; production code that needs a stable toolchain commonly uses a crate such as `wide`, which provides stable portable types over architecture intrinsics. That crate path is named here as the standard alternative; it was not compiled for this paper and therefore carries no verified claims.

**Failure modes.**

- Nightly-only availability: `std::simd` cannot be used in a stable release binary on the verified toolchain.
- API churn between nightly versions (observed directly: `lanes_lt` → `simd_lt`).
- Assuming portable means optimally wide everywhere — semantics port, register counts do not.
- Forgetting the remainder loop (E3), which silently drops tail elements if the main loop simply stops.

---

## 6. E3. Loading, Storing, and the Remainder

**Intent.** Move data between slices and vector values safely, for any length — including lengths that are not multiples of the lane count.

**Problem.** Real slices have arbitrary lengths. A kernel written for exact multiples either panics, reads out of bounds, or drops the tail.

**Mechanism.** `from_slice` loads exactly `N` lanes from a slice start and panics if fewer remain; `to_array` / `copy_to_slice` (where available) store back. Control therefore stays in safe Rust: the loop index advances by `N` while a full vector remains, and a short scalar loop handles the rest. This "main vector loop + scalar tail" pattern is the canonical shape of every hand-written kernel in this paper. Verified form:

```rust
fn clamp8(v: &mut [f32]) {
    let lo = f32x8::splat(0.0);
    let hi = f32x8::splat(10.0);
    let mut i = 0;
    while i + 8 <= v.len() {
        let chunk = f32x8::from_slice(&v[i..i + 8]);
        let out = chunk.simd_clamp(lo, hi);
        v[i..i + 8].copy_from_slice(&out.to_array());
        i += 8;
    }
    while i < v.len() {           // scalar remainder: at most 7 elements
        v[i] = v[i].clamp(0.0, 10.0);
        i += 1;
    }
}
```

**Cost model.** The tail costs at most `N - 1` scalar iterations per call — negligible for large inputs, dominant for tiny ones (see E9 on small-input overhead). The bounds checks in `from_slice(&v[i..i + 8])` are eliminated by LLVM when the loop condition proves the range valid, which the `while i + 8 <= v.len()` guard does.

**Failure modes.** (i) Omitting the tail: wrong results for non-multiple lengths, caught only if tests use odd lengths — section 17 makes odd-length tests mandatory. (ii) Calling `from_slice` on the tail directly: panic at run time. The correct handling is the scalar tail above, or loading a full vector that overlaps the end and storing only the needed prefix (a more advanced idiom with its own aliasing care). (iii) Using unaligned raw-pointer loads from `std::arch` when a slice load suffices (E6–E7): the safe API already performs the unaligned load the hardware supports.

---

## 7. E4. Arithmetic, FMA, and Horizontal Reductions

**Intent.** Compute lane-wise arithmetic and collapse a vector to a scalar — the operation that distinguishes a dot product from an element-wise product.

**Problem.** Element-wise operations map one vector to one vector. A dot product needs the opposite: a **horizontal reduction**, combining lanes across the register into one scalar. This is also where floating-point reassociation (section 2.4) becomes visible.

**Mechanism.** `Simd` provides `reduce_sum`, `reduce_max`, `reduce_min`, `reduce_prod`, and others. The standard dot-product idiom keeps an accumulator *vector*: each iteration multiplies two loaded vectors and adds the product into the accumulator lanes without any horizontal communication. Only once, after the loop, does `reduce_sum()` combine the lanes (typically a short shuffle tree). FMA (`mul_add` on the `StdFloat` trait) computes `a * b + c` per lane with one rounding per lane, matching the scalar `f32::mul_add` semantics.

```rust
use std::simd::prelude::*;
use std::simd::StdFloat; // mul_add, sqrt live here

fn dot_simd(a: &[f32], b: &[f32]) -> f32 {
    let mut acc = f32x8::splat(0.0);
    let mut i = 0;
    while i + 8 <= a.len() {
        let va = f32x8::from_slice(&a[i..i + 8]);
        let vb = f32x8::from_slice(&b[i..i + 8]);
        acc = va.mul_add(vb, acc); // fused: one rounding per lane
        i += 8;
    }
    let mut s = acc.reduce_sum(); // the only horizontal step
    while i < a.len() {
        s += a[i] * b[i];
        i += 1;
    }
    s
}
```

The verified behaviour of the primitive operations (nightly, host run) is element-wise independent: for `v = [1,2,3,4,5,6,7,8]`, `v.mul_add(splat(2), splat(1)) = [3,5,7,9,11,13,15,17]`, `sqrt(v) = [1, 1.4142135, …, 2.828427]`, and `i32x16` over `0..16` reduces to `120`. Element-wise results match scalar computation lane by lane; reductions need not match a sequential sum, for the reason given in section 2.4.

**Cost model.** The accumulator keeps the loop free of horizontal shuffles; the single final reduction costs O(log lanes) shuffles. Unrolling with multiple accumulators (two or four vectors) hides multiply-add latency on wide machines; one accumulator suffices to demonstrate the idiom and already saturates the simple loop measured in section 13.

**Failure modes.** (i) Reducing inside the loop (for example `acc.reduce_sum()` per iteration): correct but serializes the pipeline and forfeits most of the gain. (ii) Bitwise-equality tests against the scalar reference: the verified experiment in section 13 produced `21113110.0` (scalar) vs `21119202.0` (vector) for the same inputs over one million elements — a relative difference of about 3×10⁻⁴ arising purely from reassociation, in code where every element-wise step was correct. Tests must compare with a tolerance scaled to the summation length and magnitude. (iii) Assuming `mul_add` always emits a hardware FMA: without a target feature enabling FMA, it is lowered to a library-equivalent sequence; results remain IEEE-correct for the fused semantics only where the trait contract applies, so dispatch (E8) governs whether the fast path exists.

---

## 8. E5. Masks, Comparisons, Select, and Clamp

**Intent.** Express per-lane conditional behaviour — "for lanes where x &lt; 5, keep x, else zero" — without branching per element.

**Problem.** Scalar `if` inside a loop both blocks autovectorization and executes a branch per element. Vector code replaces the branch with data: a mask vector, and a blend.

**Mechanism.** Comparisons on `Simd` values (`simd_lt`, `simd_le`, `simd_gt`, `simd_ge`, `simd_eq`, `simd_ne` via `SimdPartialOrd`) produce a mask type (`mask32x8` for `f32x8` elements) holding one boolean per lane. `mask.select(a, b)` chooses lane-wise from `a` where the mask is true and from `b` where false — the portable spelling of the hardware blend/bit-select operation. `simd_clamp(lo, hi)` is the fused convenience for the common min/max pattern. Verified on the host:

```rust
let v = f32x8::from_array([1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0]);
let m = v.simd_lt(f32x8::splat(5.0)); // mask32x8: [t,t,t,t,f,f,f,f]
let kept = m.select(v, f32x8::splat(0.0)); // [1,2,3,4,0,0,0,0]
let clamped = v.simd_clamp(f32x8::splat(2.0), f32x8::splat(6.0)); // [2,2,3,4,5,6,6,6]
```

The bottom-up lesson is that masking is how control flow becomes data flow: both branches are computed and selected. That is correct and often fast for arithmetic, but it means a masked-off lane may still execute an operation whose scalar analogue would have been skipped — with consequences for operations that trap, divide by zero (IEEE rules make float division-by-zero non-trapping and produce infinities, so this is benign for floats), or are expensive (transcendentals). Section 12 returns to masked execution on AVX-512, where the mask can suppress faults and memory access as well as selection.

**Cost model.** One compare + one blend replaces `N` branches. The cost is computing both sides; select is profitable when both sides are cheap arithmetic, questionable when one side is a rare, expensive call — the scalar branch (or a compress/partition strategy) may then win.

**Failure modes.** (i) Mask/element type mismatch: the mask must be the `mask{elem}x{lanes}` companion of the data vector; the compiler catches mismatches, which is the type system's main contribution here. (ii) Expecting short-circuit semantics: `select` evaluates both operands; expressions with side effects cannot be placed inside. (iii) NaN behaviour differs by operation: comparisons with NaN are false under IEEE semantics, so `simd_lt` lanes involving NaN select the false branch — usually desired, but it must be a conscious choice in validation code.

---

## 9. E6. NEON Intrinsics on AArch64 (Stable)

**Intent.** Name exact AArch64 NEON (Advanced SIMD) instructions when portable types cannot express the operation, cannot hit the required instruction, or stable-toolchain code is required.

**Problem.** `std::simd` is nightly-only on the verified toolchain, while `std::arch::aarch64` is stable. Production AArch64 code that needs guaranteed vector instructions today uses intrinsics behind `unsafe`.

**Mechanism.** NEON intrinsics in `std::arch::aarch64` wrap ARM's intrinsic functions: `vld1q_f32` loads four floats (`float32x4_t`, suffix `q` = 128-bit, `f32` = element type), `vdupq_n_f32` broadcasts a scalar to all lanes, `vaddq_f32` / `vmulq_f32` / `vfmaq_f32` are lane-wise add, multiply, and fused multiply-add, `vst1q_f32` stores, `vcgtq_f32` compares greater-than producing a bit-mask vector, `vbslq_f32` bit-selects, and `vaddvq_f32` / `vmaxvq_f32` are horizontal reductions. The naming encodes the type in the suffix; the `unsafe` contract is that the caller guarantees valid pointers, sufficient length, and met feature requirements. NEON is mandatory on AArch64 and is enabled by default for the host target, so these calls need no runtime gate on this platform; on other targets, the same discipline as E7 applies.

**Implementation.** The following was compiled and run on stable 1.100.0 on the host (release):

```rust
#[cfg(target_arch = "aarch64")]
use std::arch::aarch64::*;

fn main() {
    #[cfg(target_arch = "aarch64")]
    unsafe {
        let a = vld1q_f32([1.0f32, 2.0, 3.0, 4.0].as_ptr());
        let b = vdupq_n_f32(10.0);
        let c = vaddq_f32(a, b);
        let mut out = [0.0f32; 4];
        vst1q_f32(out.as_mut_ptr(), c);
        // out = [11, 12, 13, 14]

        let r = vfmaq_f32(vdupq_n_f32(1.0), a, b); // 1 + a*10
        let mut o2 = [0.0f32; 4];
        vst1q_f32(o2.as_mut_ptr(), r);
        // o2 = [11, 21, 31, 41]

        let mask = vcgtq_f32(a, vdupq_n_f32(2.0)); // a > 2 ?
        let sel = vbslq_f32(mask, b, a);           // select b where true
        // sel = [1, 2, 10, 10]

        println!("hsum={} hmax={}", vaddvq_f32(c), vmaxvq_f32(a)); // 50, 4
    }
}
```

**Cost model.** One intrinsic maps to (typically) one instruction; the cost is the unsafe audit surface: every pointer argument is a proof obligation. The compensating benefit on stable Rust is real today, whereas E2's benefit is the cleaner API on nightly.

**Failure modes.** (i) Pointer/length errors: `vld1q_f32` reads four floats from the pointer unconditionally; a three-element remainder over-reads — the portable `from_slice` panic is replaced by undefined behaviour. The scalar-tail discipline of E3 must be re-implemented by hand. (ii) Executing a feature-gated intrinsic without the feature: on kernels beyond baseline NEON (for example dot-product extensions), the function must carry `#[target_feature(enable = "...")]` and be called only after runtime detection (E8); violating the contract is undefined behaviour, in practice an illegal-instruction fault. (iii) Copying intrinsics across architectures: NEON names have no x86 meaning, so E6 code is AArch64-only by construction and needs a portable or scalar fallback for other targets.

---

## 10. E7. x86 SSE/AVX Intrinsics and `#[target_feature]`

**Intent.** The x86 counterpart of E6: SSE (128-bit) and AVX/AVX2 (256-bit) intrinsics, with FMA and AVX-512 as further feature steps.

**Problem.** x86 feature levels are optional and fragmented — SSE2 is baseline on x86\_64, AVX2 and FMA are widespread but not universal, AVX-512 is workstation/server-class — so every non-baseline call site acquires a dispatch obligation (E8).

**Mechanism.** Intrinsics in `std::arch::x86_64` map Intel's naming scheme to Rust: `_mm256_loadu_ps` loads eight floats unaligned (`256` = register bits, `ps` = packed single-precision), `_mm256_set1_ps` broadcasts, `_mm256_mul_ps` multiplies lane-wise, `_mm256_storeu_ps` stores unaligned, reserving `_mm256_load_ps` / `_mm256_store_ps` for the *aligned* contract (section 12). Functions using non-baseline features are marked `#[target_feature(enable = "avx2,fma")]`, which permits the compiler to emit those instructions inside the function and makes the function `unsafe` to call. The caller must have established, by compile-time `cfg` or by runtime detection (E8), that the CPU supports the features.

**Implementation.** The following was cross-checked with `cargo check --target x86_64-unknown-linux-gnu` on stable 1.100.0 and **not executed** (no x86-64 host available; see section 1.4):

```rust
#[cfg(target_arch = "x86_64")]
use std::arch::x86_64::*;

#[cfg(target_arch = "x86_64")]
#[target_feature(enable = "avx2,fma")]
unsafe fn scale8_avx2(src: *const f32, dst: *mut f32) {
    let v = _mm256_loadu_ps(src);       // 8 floats, unaligned load
    let two = _mm256_set1_ps(2.0);      // broadcast
    let r = _mm256_mul_ps(v, two);
    _mm256_storeu_ps(dst, r);           // unaligned store
}

fn main() {
    #[cfg(target_arch = "x86_64")]
    unsafe {
        if is_x86_feature_detected!("avx2") && is_x86_feature_detected!("fma") {
            let a = [1.0f32; 8];
            let mut o = [0.0f32; 8];
            scale8_avx2(a.as_ptr(), o.as_mut_ptr());
            println!("avx2 x2 {:?}", o);
        }
    }
}
```

**Cost model.** As in E6: instruction-level control in exchange for an unsafe, target-gated call contract. The additional x86 cost is dispatch management across several feature levels (SSE2 → AVX → AVX2+FMA → AVX-512), each needing its own `#[target_feature]` kernel or a shared multi-versioning approach.

**Failure modes.** (i) Calling a `#[target_feature]` function without the feature: undefined behaviour (illegal instruction) — the single most consequential SIMD bug class on x86. (ii) Using aligned loads (`_mm256_load_ps`) on unaligned pointers: undefined behaviour by contract, fault or corruption in practice; unaligned loads (`loadu`) are the safe default on modern CPUs, with alignment reserved for proven layouts (E9). (iii) Assuming AVX-512 availability from AVX2 detection: each feature string is an independent runtime query (E8). (iv) Frequency and widthdouble-pumping concerns on some older AVX-512 implementations are hardware-specific and must be measured, not assumed (E9).

---

## 11. E8. Compile-Time Flags vs Runtime Dispatch

**Intent.** Decide, for any given binary, *where* the question "does this CPU have feature X?" is answered: at compile time, at load time, or not at all.

**Problem.** A binary that assumes AVX2 fails on a pre-AVX2 CPU; a binary that assumes only SSE2 leaves performance unused on modern hardware. Rust provides both mechanisms, and confusing them is a correctness hazard, not a style issue.

**Mechanism.** Compile-time knowledge is available as `cfg!(target_feature = "neon")` (the host probe printed `true` for NEON) and at the function level as `#[target_feature(enable = "...")]`. Compiler flags `-C target-cpu=native` or `-C target-feature=+avx2` bake assumptions into the whole binary. Runtime knowledge is available as macros: `is_x86_feature_detected!("avx2")`, `is_aarch64_feature_detected!("dotprod")`, which query the CPU (CPUID on x86, ID registers on AArch64) and cache the result. The verified host probe printed `neon=true, dotprod=true, i8mm=false, sve=false, sve2=false` on the M1 Pro: NEON is baseline, but optional AArch64 extensions are genuinely absent and must be detected if used. The disciplined dispatch pattern (verified on the host for the NEON kernel) is:

```rust
#[cfg(target_arch = "aarch64")]
#[target_feature(enable = "neon")]
unsafe fn add4_neon(a: &[f32; 4], b: &[f32; 4]) -> [f32; 4] {
    use std::arch::aarch64::*;
    let va = vld1q_f32(a.as_ptr());
    let vb = vld1q_f32(b.as_ptr());
    let r = vaddq_f32(va, vb);
    let mut o = [0.0f32; 4];
    vst1q_f32(o.as_mut_ptr(), r);
    o
}

fn add4(a: &[f32; 4], b: &[f32; 4]) -> [f32; 4] {
    #[cfg(target_arch = "aarch64")]
    if std::arch::is_aarch64_feature_detected!("neon") {
        return unsafe { add4_neon(a, b) }; // sound: feature checked, kernel gated
    }
    let mut o = [0.0f32; 4];
    for i in 0..4 { o[i] = a[i] + b[i]; } // portable scalar fallback
    o
}
```

The contract has two halves that must match: the *kernel* declares its requirement (`#[target_feature(enable = ...)]`), and the *caller* discharges it (runtime detection, or a compile-time `cfg` that proves the target includes the feature). Choosing the kernel implementation first and the check second inverts the proof and is the standard origin of illegal-instruction bugs.

**Cost model.** Runtime detection costs one cached query per call site decision (typically hoisted to program or object initialization, or resolved once into a function pointer). Compile-time baking costs nothing at run time and everything in portability. A dispatched binary pays in code size: one kernel per supported feature level, plus fallbacks.

**Failure modes.** (i) Bare `#[target_feature(enable = "avx2")]` kernels called unconditionally in a distributed binary. (ii) Whole-binary `-C target-cpu=native` shipped to users with older CPUs. (iii) Detecting one feature and assuming its usual companions (AVX2 without FMA, or SVE without SVE2) — each feature is queried independently. (iv) Performing detection inside a hot loop instead of once per dispatch decision; the macro is cached, but the branch and call structure still belong outside the kernel.

---

## 12. E9. Deeper System Engineering: Alignment, Bandwidth, Gather/Scatter, SVE and AVX-512

**Intent.** Explain the topics that lie beneath lane arithmetic and determine whether correct vector code achieves its expected speed on real systems. This entry collects the "deeper systems" concerns a beginner meets shortly after `f32x8`: alignment and ABI, cache and bandwidth limits, gather/scatter, and the two variable-length/masked extensions (ARM SVE/SVE2 and Intel/AMD AVX-512).

**Problem.** Lane-level correctness (E2–E5) is necessary but not sufficient. Production SIMD failures are usually memory-system failures: faulting aligned loads, bandwidth saturation misdiagnosed as compute slowness, gather-heavy kernels that lose to scalar code, or portable kernels that silently double-pump on a narrower register machine.

**Mechanism — alignment and ABI.** Aligned vector loads (`_mm256_load_ps`, aligned `vmovaps`) require the address to be a multiple of the vector width (32 bytes for AVX registers, 16 for NEON/SSE); violating the contract is undefined behaviour. Unaligned loads (`_mm256_loadu_ps`, `vld1q` on ordinary pointers, `from_slice`) impose no such requirement and, on modern out-of-order cores, cost little when the address happens to be aligned and modestly more when it crosses a cache-line boundary. The systems rule is therefore asymmetric: default to unaligned/safe loads; adopt aligned loads only with a proven allocation layout (aligned allocator, structure-of-arrays with padded bases), and document the proof at the call site. At the ABI level, vector types cross function boundaries in vector registers under the platform ABI — one more reason wide portable types should stay inside kernels rather than appear in public interfaces without thought. `#[repr(...)]` alignment attributes exist for the rare layout that must guarantee alignment, with the obligation to keep every construction site honest.

**Mechanism — cache and bandwidth.** Section 2.3's roofline rule becomes a measurement procedure: time the kernel at a working-set size that fits in L1/L2 cache and again at a size that streams from DRAM. If the large-size time scales with bytes rather than operations, the kernel is bandwidth-bound and further vectorization (more lanes, FMA, wider types) will not help; the remaining wins are reduced traffic (narrower element types, compression, avoiding re-reads) and prefetch-friendly access. Conversely, a cache-resident compute-bound kernel is where E2/E6/E7 pay off. Cache-line effects also explain why an in-place transform over a slice can be slower than the same transform over a padded, line-aligned buffer — and why batching small vectors (E3's tail-dominated regime) favours scalar code.

**Mechanism — gather and scatter.** Element-wise contiguous access is the fast path. **Gather** (load lanes from strided addresses) and **scatter** (store lanes to strided addresses) exist on AVX2 (`vgather*`) and AVX-512, and in restricted forms on NEON/SVE, but each lane becomes a separate cache access, often with TLB pressure. A gather kernel is frequently slower than the scalar loop it replaced. The systems guidance is to restructure data (structure-of-arrays, blocked layouts, sorting of indices) so the hot loop is contiguous, and to treat gather/scatter as a measured last resort, not a default. Portable `std::simd` gather/scatter support has historically been limited and unstable; assuming it exists in a given nightly is unsafe — check the toolchain.

**Mechanism — SVE/SVE2 and AVX-512 (variable length and masking).** Two newer designs loosen the fixed register widths of section 2.1. ARM's Scalable Vector Extension (SVE, and SVE2 in Armv9-class cores) makes the vector length implementation-defined within a range (128–2048 bits) and expresses loops with predication: a mask register enables lanes per iteration, letting one binary use whatever length the machine provides, with the tail handled by disabling lanes rather than a scalar remainder. AVX-512 fixes 512-bit registers but adds per-lane mask registers (k registers) that predicate operations, loads, and stores — including fault suppression for masked-off lanes, which makes some bounds reasoning dramatically simpler on the hot path. The host probe is instructive here: the M1 Pro reports `sve=false, sve2=false` and NEON is its baseline vector ISA, so SVE code paths are irrelevant to this machine and must be runtime-gated (E8) wherever they appear. The portability moral generalises: *predication (masks that gate execution and memory access) is the direction of modern vector ISAs*, and portable `select`-style masking (E5) is the software analogue available today.

**Cost model.** Alignment discipline costs layout complexity. Bandwidth awareness costs a measurement step. Gather/scatter costs unpredictable latency. SVE/AVX-512 paths cost additional dispatched kernels (E8) for machines that have the features — justified only when the deployment fleet contains them in proportion.

**Failure modes.** (i) Aligned load on an unproven pointer. (ii) Optimizing arithmetic in a bandwidth-bound kernel. (iii) Gather/scatter adopted without a scalar baseline comparison. (iv) Shipping an SVE or AVX-512 kernel without runtime detection because the development machine happened to support it. (v) Assuming `f32x8` is one instruction everywhere (section 2.1): on NEON it is two registers and roughly twice the instruction count of the AVX form — still often profitable, never free.

---

## 13. Measurement Methodology

This paper's single timing experiment is reported as an existence proof, not as a performance claim. Dot products over two 1,000,000-element `f32` slices (values `(i mod 97)·0.01` and `(i mod 89)·0.02`) were computed 50 times each in release mode (`opt-level = 3`) on the host, once with the scalar iterator form (E1) and once with the portable `f32x8` form (E4):

| Kernel | Total (50 × 1M) | Sum result |
| --------------------------------- | --------------- | ---------- |
| Scalar (`iter().zip().sum()`) | 76.13 ms | 21113110.0 |
| Portable `f32x8` + `reduce_sum()` | 7.83 ms | 21119202.0 |

The vector form was about an order of magnitude faster *on this cache-resident, compute-bound shape on this machine*, and its sum differed from the scalar reference by reassociation alone (section 7). Three cautions govern any stronger claim. First, a single informal `Instant` timing has no warmup accounting, no repetition statistics, and no frequency control; a publishable measurement would use a harness such as Criterion (`std::hint::black_box` to prevent dead-code elimination, warmup iterations, confidence intervals) and report the working-set regime (section 12). Second, the scalar baseline's `.sum()` does not vectorize its reduction (E1, failure mode iii), so part of the gap is reducible by restructuring rather than by intrinsics. Third, debug builds, other CPUs, other element widths, and streaming sizes can each reverse or erase the gap. The methodology — baseline first (E1), explicit vector second (E2), measurement with tolerances that respect reassociation — is the transferable content; the numbers are local.

---

## 14. Synthesis: A Production Dot Product in Three Layers

The catalog composes into one procedure. Start scalar (E1); if the reduction stays scalar or timing proves the loop compute-bound and underperforming, move the kernel body to portable vectors (E2–E5); if a specific instruction is required, or the stable toolchain forbids `std::simd`, drop to intrinsics behind dispatch (E6–E8); apply systems checks (E9) whenever loads fault, timings plateau, or access becomes strided. The verified nightly kernel (E4) with its scalar tail is the portable core; in a stable binary the same shape is expressed either by letting LLVM vectorize E1 or by duplicating the kernel in NEON/AVX intrinsics behind E8 dispatch, with the scalar code retained as the universal fallback. At every layer the invariants are identical — full vectors in the main loop, scalar tail, one horizontal reduction at the end, tolerance-based tests — which is why the layers are interchangeable during migration.

---

## 15. Decision Matrix

| If you need | Prefer | Consider instead | Avoid |
| ------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------- | ------------------------------------------------ |
| Speed on a simple element-wise loop | E1 scalar + `--release`, inspect asm | E2 portable vectors | Intrinsics before checking E1 |
| Guaranteed vector reduction (dot product) | E2 `f32x8` + `reduce_sum`, scalar tail | Stable crate (`wide`-style) or E6/E7 dispatched kernels | Bitwise tests vs scalar sum |
| Stable-toolchain explicit vectors | E6/E7 intrinsics behind E8 dispatch | E1 autovectorization | Nightly-only `std::simd` in a release binary |
| One exact instruction (FMA, dot-product, shuffle) | E6/E7 with `#[target_feature]` + detection | Portable equivalent if it lowers to it | Ungated `target_feature` calls |
| Portable library code for unknown CPUs | E1, then E8-dispatched kernels | E2 with per-target lane tuning | `-C target-cpu=native` binaries for distribution |
| Strided/indirect access patterns | Data-layout restructure (SoA, blocking) | Measured gather/scatter | Blind gather/scatter conversion |
| Tiny inputs (tail-dominated) | Scalar loop | — | Vector kernel with fixed overhead |

---

## 16. Anti-Patterns

| Anti-pattern | Symptom | Why it harms | Remedy |
| ------------------------------------------------ | ------------------------------------------ | -------------------------------- | -------------------------------------------------- |
| Intrinsics first, questions later | Unsafe, single-arch code; no gain measured | Forfeits portability and safety | E1 baseline, asm inspection, then E2 |
| `target-cpu=native` shipped binary | Illegal instruction on older user CPUs | Binary assumes the build machine | E8 runtime dispatch |
| Aligned load on ordinary pointer | Fault / UB | Contract violated | `loadu` / `vld1q` / `from_slice` defaults (E9) |
| Reduction inside the loop | Correct but slow | Serializes the pipeline | Vector accumulator, one `reduce_sum` (E4) |
| Exact-equality float tests | Flaky failures after vectorization | Reassociation changes rounding | Tolerances scaled to length (E4, §13) |
| Dropped remainder | Wrong tails, odd lengths fail | Tail elements never processed | Mandatory scalar tail + odd-length tests (E3) |
| No dispatch check before `target_feature` kernel | Illegal instruction | UB by contract | Detection discharges the kernel's requirement (E8) |
| Optimizing a bandwidth-bound loop | No speedup despite wider vectors | Wrong roof | Working-set measurement (E9, §13) |

---

## 17. Verification Checklist

Static (before running):

- [ ] Feature requirement of every `#[target_feature(...)]` kernel is discharged by `cfg` or runtime detection at every call site (E8).
- [ ] Every raw-pointer load/store length matches the proven slice length; remainders use the scalar tail (E3, E6).
- [ ] Aligned loads are used only with a documented alignment proof; defaults are unaligned (E9).

Dynamic (correctness):

- [ ] Odd lengths, empty slices, and lengths `N-1`, `N`, `N+1` for lane count `N` are tested (E3).
- [ ] Scalar reference comparison uses tolerances for reductions and exact equality only for element-wise operations (E4).
- [ ] NaN and infinity inputs behave as intended under `simd_*` comparisons and `select` (E5).
- [ ] The kernel is run on each target architecture it claims to support, or the unsupported path is the tested scalar fallback.

Performance:

- [ ] A scalar baseline was timed in `--release` before vectorizing (E1, §13).
- [ ] Generated assembly (or a profile) confirms vector instructions in the hot loop.
- [ ] Working-set size is reported with every timing; cache-resident and streaming regimes are distinguished (E9).
- [ ] Tests/benchmarks prevent dead-code elimination (`black_box` or equivalent) and use warmup (§13).

Review:

- [ ] Nightly-only APIs (`std::simd`) are absent from stable release code, or the toolchain pin is explicit (E2).
- [ ] New kernels state their fallback (scalar or dispatched) in the module documentation.

---

## 18. Threats to Validity

All executed results come from one machine (Apple M1 Pro, AArch64/NEON), one operating system, and two toolchain builds (stable and nightly 1.100.0 on the dates in section 1.4). The x86-64 AVX2 example was compile-checked against `x86_64-unknown-linux-gnu` but not executed; its run-time behaviour, and all SVE/SVE2 and AVX-512 discussion, rest on vendor documentation rather than measurement. The `std::simd` API is unstable and renamed between versions (observed in this environment: `lanes_lt` superseded by `simd_lt`); names in sections 5–8 are verified for the stated nightly and may age. The timing in section 13 is a single informal measurement without a benchmarking harness, repetition statistics, or frequency control, and is offered only as an existence proof with its reassociation caveat. Crates such as `wide` are named as the standard stable alternative but were not compiled for this paper. References were selected from primary documentation and standard texts; no database lookup was performed to re-verify bibliographic details beyond author, year, and title.

---

## 19. Conclusion

Three principles recur across every entry. First, **vectorization is a property of loop shape and proof obligations, not of API surface**: give LLVM independent iterations and it vectorizes for free; spell lanes when the proof fails, especially for reductions; name instructions only when the exact instruction is the requirement. Second, **every layer above scalar code trades a guarantee**: portable types trade toolchain stability for guaranteed lanes, and intrinsics trade portability and compile-time safety for instruction-level control, discharged by `target_feature` plus runtime detection on pain of illegal instructions. Third, **floating-point vector code changes rounding by design** — reassociation in reductions and fusion in FMA — so correctness arguments and tests must be tolerance-based, and speed claims must name their working-set regime. A reader who internalises the lane arithmetic of section 2, writes the main-loop-plus-tail shape of E3, accumulates without reducing until the end (E4), and discharges feature contracts before calling gated kernels (E8) can use SIMD in Rust safely at any layer — and can tell, from measurement rather than folklore, whether the next layer is worth its cost.

Suggested learning path: (1) vectorize E1 loops and read the emitted assembly; (2) rewrite a reduction as E4 with odd-length tests; (3) express a conditional transform with E5 masks; (4) read one NEON kernel (E6) and one AVX2 kernel (E7) side by side, then write the E8 dispatch that chooses between them; (5) repeat one timing at cache-resident and streaming sizes (E9, section 13) before believing any speedup, including the ones in this paper.

---

## 20. References

**Rust and platform documentation**

- Rust Project. *The Rust Reference* — target features, `cfg`, and platform support. rust-lang.org.
- Rust Project. *std::arch* documentation — NEON intrinsics (`std::arch::aarch64`) and x86 intrinsics (`std::arch::x86_64`), `#[target_feature]`, and `is_*_feature_detected!` macros.
- Rust Project. *portable\_simd* tracking issue #86656 and `std::simd` documentation (nightly).
- Intel Corporation. *Intel Intrinsics Guide* — SSE/AVX/AVX-512 intrinsic reference.
- Arm Limited. *Arm Architecture Reference Manual for A-profile architectures* — NEON, SVE, and SVE2 instruction set descriptions.

**Architecture and floating point**

- Flynn, M. J. (1972). Some Computer Organizations and Their Effectiveness. *IEEE Transactions on Computers*.
- Hennessy, J. L., &amp; Patterson, D. A. (2019). *Computer Architecture: A Quantitative Approach* (6th ed.). Morgan Kaufmann.
- Williams, S., Waterman, A., &amp; Patterson, D. (2009). Roofline: An Insightful Visual Performance Model for Multicore Architectures. *Communications of the ACM*.
- Goldberg, D. (1991). What Every Computer Scientist Should Know About Floating-Point Arithmetic. *ACM Computing Surveys*, 23(1).
- Muller, J.-M., et al. (2018). *Handbook of Floating-Point Arithmetic* (2nd ed.). Birkhäuser.
- IEEE (2019). *IEEE Standard for Floating-Point Arithmetic* (IEEE 754-2019).

---

*Verification note.* Host examples: compiled and executed on Apple M1 Pro, `aarch64-apple-darwin`, Rust 1.100.0 stable (`0ef1bc386`, 2026-11-09) and 1.100.0-nightly (`809936eac`, 2026-09-12), `--release` / `opt-level = 3` unless stated. The x86-64 example in section 10 was compile-checked for `x86_64-unknown-linux-gnu` only. The timing in section 13 is a single informal measurement, not a benchmark-harness result.
