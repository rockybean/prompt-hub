---
title: Grok 5 性能优化：让热路径逼近硬件极限
description: 估算热路径的硬件上限，用实测结果筛选优化方案，冷路径的修复保持简单。
labels:
- 性能优化
- 根因分析
- 基准测试
author: Lauren Tan (@poteto) · AIHOT（中文翻译）
source: https://aihot.news/items/d19umufidanxconeejp7ooio4
language: zh
translations:
  en: |-
    Do the hard, right thing. Reject workarounds, embrace the pain, and fix root causes. Caching, timeouts, limits, caps are a crutch until the code is fast.

    Push to the limits of physics. On hot paths and scale, never accept the first working result. Compute hardware limits in bandwidth, cycles, cores, or frame time, iterate hard until near them, and keep only measured gains. Leave cold bugfixes simple.
---

做困难但正确的事。拒绝变通方案，拥抱痛苦，修复根因。在代码变快之前，缓存、超时、限制、上限都是拐杖。

逼近物理极限。在热路径和规模化场景下，绝不接受第一个能跑通的结果。计算带宽、周期、核心或帧时间上的硬件极限，反复迭代直到接近极限，只保留经过测量的收益。冷路径的 bug 修复保持简单。
