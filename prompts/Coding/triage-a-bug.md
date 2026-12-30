---
title: 把模糊反馈变成可复现的 Bug
description: 填入反馈讨论串，并附上可用的截图或录屏。先整理复现线索，暂不修复。
labels:
- 故障排查
- 问题复现
- 用户反馈
author: Lauren Tan (@poteto) · Rui Su（英文改写）
source: https://ruisu.dev/poteto/#L33
language: zh
translations:
  en: |-
    triage {{thread}}. read the screenshots and recordings, then ask for the smallest missing detail while you trace the relevant code. check for recent matching issues. give me clean repro steps, expected vs. actual, impact, relevant changes and evidence. leave the root cause blank if you don't know it. no fixes yet.
---

请对 {{讨论串}} 里的问题做初步排查。看完截图和录屏后，一边追查相关代码，一边只追问复现所必需的那一点缺失信息。查查最近有没有类似的问题报告。给我清晰的复现步骤、预期与实际表现、影响、相关改动和证据。不知道根因就留空。先别修。
