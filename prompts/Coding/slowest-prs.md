---
title: 找出最慢的 PR
description: 按指定天数回查 PR，筛选可能引入性能问题的改动。天数只填数字，例如「30」。
labels:
- 性能优化
- 代码审查
- PR
author: 数字生命卡兹克
source: https://aihot.news/prompts/slowest-prs
language: zh
---

全面分析最近{{天数}}天里的所有的PR，找出最慢的那几个，看看有没有导致卡顿、可以优化的地方。
