# 编程助手实测

账本更新 2026-12-27 UTC · 5 道题 · 3 个参评组合 · 初步观察

19 条正式记录，确认启动 18 次，未确认启动 1 次

待评测 · 架构设计、技术文档

## 编码 · GPT-6.3 Astra × Codex

推荐 · 最快通过

| 组合 | 质量 | 均时 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 × Claude Code | 100% | 216.99s | 通过 | — | 100% | provisional | — |
| DeepSeek V4.1 Flash × Pi | — | 14.7s | 模型错误 | — | 0% | N/A | — |
| Gemini 4 Carbon × Antigravity | — | 11.95s | 执行错误 | — | 0% | N/A | — |
| GPT-6.3 Astra × Codex | 100% | 83.38s | 通过 | — | 100% | provisional | — |

## 代码评审 · Claude Opus 5.6 × Claude Code

推荐 · 最快通过

| 组合 | 质量 | 均时 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 × Claude Code | 100% | 9.6s | 通过 | — | 100% | provisional | — |
| DeepSeek V4.1 Flash × Pi | — | 14.65s | 模型错误 | — | 0% | N/A | — |
| Gemini 4 Carbon × Antigravity | 100% | 158.63s | 通过 | — | 100% | provisional | — |
| GPT-6.3 Astra × Codex | 100% | 39.93s | 通过 | — | 100% | provisional | — |

## 代码探索 · 无人通过

无人通过 · 最高 55%，需人工核对

| 组合 | 质量 | 均时 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 × Claude Code | 55% | 111.06s | 未通过 | — | 100% | provisional | — |
| DeepSeek V4.1 Flash × Pi | — | 14.66s | 模型错误 | — | 0% | N/A | — |
| Gemini 4 Carbon × Antigravity | — | 300s | 超时 | — | 0% | N/A | — |
| GPT-6.3 Astra × Codex | 9% | 55.33s | 未通过 | — | 100% | provisional | — |

## 数据分析 · Claude Opus 5.6 × Claude Code

推荐 · 最快通过

| 组合 | 质量 | 均时 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 × Claude Code | 100% | 27.49s | 通过 | — | 100% | provisional | — |
| DeepSeek V4.1 Flash × Pi | — | — | 中断 | — | 0% | N/A | — |
| Gemini 4 Carbon × Antigravity | — | 300s | 超时 | — | 0% | N/A | — |
| GPT-6.3 Astra × Codex | 100% | 29.6s | 通过 | — | 100% | provisional | — |

## 故障排查 · Claude Opus 5.6 × Claude Code

推荐 · 最快通过

| 组合 | 质量 | 均时 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 × Claude Code | 100% | 16.76s | 通过 | — | 100% | provisional | — |
| Gemini 4 Carbon × Antigravity | 100% | 125.12s | 通过 | — | 100% | provisional | — |
| GPT-6.3 Astra × Codex | 100% | 23.22s | 通过 | — | 100% | provisional | — |

DeepSeek V4.1 Flash × Pi 完成率 0%，暂不排名（模型错误、中断）。

## 成本与样本

API 成本倍率暂不可比。订阅或缺少有效扣额时，不能用耗时推算费用。

14 题通过双校验，4 个执行器通过连通。52 条离线对照和 7 次连通尝试不参与排名。启动次数以运行耗时、执行成功或答题完成为据。缺少启动证据时，仅在账本明确记录原因时列为未启动或预算拦截。

## 避坑红灯

已评样本暂无红灯。

质量与均时按题等权，未完成计零分。完成率低于 80% 标为 N/A，缺题或题版冲突标为 insufficient。同组才可比较。仅全部有效记录通过、完成率达标、无红灯和版本冲突的组合参与推荐。质量同分并列，优先推荐均时更短者。时间缺失时不推断最快。provisional 表示初步观察，少量样本和网络波动会影响结果。
