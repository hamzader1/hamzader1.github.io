---
title: "How operators + - * / (and integer %, bitwise ops) act lane-wise on Simd values exactly as on scalars"
description: ""
pubDate: 2026-12-14
tags: [rust, systems]
draft: true
author: "Hamza"
---

# How operators + - * / (and integer %, bitwise ops) act lane-wise on Simd values exactly as on scalars

lane-wise means: lane by lane, each lane separately.

```
a = [1, 2, 3, 4 ]
b = [10, 20, 30, 40]
a * b (lane-wise) =

- lane 0: 1 * 10
- lane 1: 2 * 20
- lane 2: 3 * 30
- lane 3: 4 * 40
```

Lane 0 never touches lane 1's data.
