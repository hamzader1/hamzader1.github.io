---
title: "SSE"
description: ""
pubDate: 2026-12-14
tags: [rust, systems]
draft: true
author: "Hamza"
---

# SSE

**SSE** (Streaming SIMD Extensions) is Intel's SIMD instruction set from 1999, also supported by AMD. It uses **128-bit registers**, so it can add 4 pairs of 32-bit numbers with one instruction:

$$
[1, 2, 3, 4] + [10, 20, 30, 40] = [11, 22, 33, 44]
$$
