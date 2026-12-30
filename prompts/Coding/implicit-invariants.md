---
title: 找出系统中不能被破坏的规则
description: 审查系统依赖的隐含约束，区分能证明的结论和只检查过的范围。
labels:
- 系统设计
- 不变量
- 反例验证
author: Lauren Tan (@poteto) · Rui Su（英文改写）
source: https://ruisu.dev/poteto/#L40
language: zh
translations:
  en: |-
    find the rules this system quietly relies on. for each, give me a proof or a sequence of events that breaks it. if you only checked a bounded set of cases, say exactly where you stopped.
---

找出这个系统依赖却没有明说的规则。对每条规则，要么给出证明，要么给出一个能打破它的事件序列。如果你只检查了有限范围内的情况，请明确说出你查到了哪里。
