---
title: "Why f32x8 needs two registers on NEON"
description: ""
pubDate: 2026-12-14
tags: [rust, systems]
draft: true
author: "Hamza"
---

# Why f32x8 needs two registers on NEON

`f32x8` is **8 floats × 32 bits = 256 bits of data**, always. But the hardware shelf sizes differ:

| | Register width | Floats per register | To hold `f32x8` |
| ------------- | -------------- | ------------------- | ---------------------- |
| AVX (ymm) | 256 bits | 8 | **1 register** |
| NEON (q) | 128 bits | 4 | **2 registers** |
| AVX-512 (zmm) | 512 bits | 16 | 1 register, half empty |

So when you write portable Rust:

```rust
let c = a * b; // a, b, c are f32x8
```

- On an AVX machine, the compiler lowers this to **one** `vmulps ymm0, ymm1, ymm2` instruction — all 8 lanes in a single cycle of work.

- On your NEON machine, the compiler splits it into lanes 0–3 in one NEON register and lanes 4–7 in another, emitting **two** `fmul` instructions:

```
q0 = a[0..4] * b[0..4]
q1 = a[4..8] * b[4..8]
```

## Why it still works the same

Rust's `f32x8` is a *logical* type — a promise of "8 lanes with these semantics." The compiler owns the translation to whatever physical registers exist. Splitting is invisible in the results; it only changes the instruction count. That's the whole point of the sentence we quoted: **portable types guarantee semantics (8 correct lanes everywhere), not performance (1 instruction everywhere).**
