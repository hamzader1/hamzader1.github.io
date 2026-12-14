---
title: "SVE"
description: ""
pubDate: 2026-12-14
tags: [rust, systems]
draft: true
author: "Hamza"
---

# SVE

**SVE** (Scalable Vector Extension) is ARM's newer SIMD instruction set. Its register width is **not fixed**: each chip maker chooses a size from 128 to 2048 bits. The same program can run on all of them, because it doesn't assume a width.
