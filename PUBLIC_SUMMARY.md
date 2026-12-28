# 编程助手实测

账本更新 2026-12-27 UTC · 7 道题 · 11 个参评组合 · 初步观察

77 条正式记录，确认启动 77 次

| 组合 | 通过题数 | API 折算成本 |
| --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 4/7 题通过 | 总计 $4.18 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 1/7 题通过 | 总计 —（已知 3 题 $0.06） |
| GPT-6.2 Sol (high) × Pi · neon-core | 4/7 题通过 | 总计 $0.61 |
| GPT-6.2 Sol (xhigh) × Codex | 4/7 题通过 | 总计 $0.80 |
| GPT-6.3 Astra (high) × Codex | 4/7 题通过 | 总计 $2.35 |
| Gemini 4 Neon (high) × Antigravity | 2/7 题通过 | 总计 —（已知 5 题 $2.62） |
| Gemini 4 Neon (xhigh) × Antigravity | 3/7 题通过 | 总计 —（已知 5 题 $2.85） |
| Gemini Helium (high) × Antigravity | 4/7 题通过 | 总计 $1.88 |
| Kuka-T (high) × Claude Code (Relay) | 3/7 题通过 | 总计 — |
| MiniMax M4 (max) × Claude Code (Relay) | 3/7 题通过 | 总计 —（已知 5 题 $0.24） |
| Sprout Beta (max) × Claude Code (Relay) | 3/7 题通过 | 总计 — |

## 编码 · GPT-6.2 Sol (high) × Pi · neon-core

推荐 · 最快通过

并发更新修复 · 修复并发写入崩溃，检查数据竞争与空值处理。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 100% | 346.43s | $2.41 | 通过 | 7.39× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | — | 107.66s | $0.05 | 执行错误 | — | 0% | N/A | — |
| Gemini 4 Neon (high) × Antigravity | — | 480s | — | 超时 | — | 0% | N/A | — |
| Gemini 4 Neon (xhigh) × Antigravity | — | 480s | — | 超时 | — | 0% | N/A | — |
| Gemini Helium (high) × Antigravity | 100% | 359.04s | $1.00 | 通过 | 3.08× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex | 100% | 282.14s | $0.34 | 通过 | 1.05× | 100% | provisional | — |
| GPT-6.2 Sol (high) × Pi · neon-core | 100% | 141.78s | $0.33 | 通过 | 1× | 100% | provisional | — |
| GPT-6.3 Astra (high) × Codex | 100% | 201.65s | $1.00 | 通过 | 3.08× | 100% | provisional | — |
| Kuka-T (high) × Claude Code (Relay) | — | 480.01s | — | 超时 | — | 0% | N/A | — |
| MiniMax M4 (max) × Claude Code (Relay) | — | 480s | — | 超时 | — | 0% | N/A | — |
| Sprout Beta (max) × Claude Code (Relay) | — | 480s | — | 超时 | — | 0% | N/A | — |

## 代码评审 · Sprout Beta (max) × Claude Code (Relay)

推荐 · 最快通过

会话标识评审 · 核对会话标识规则，检查是否误报阻塞问题。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 100% | 15.01s | $0.13 | 通过 | 4.87× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | — | 1.12s | — | 执行错误 | — | 0% | N/A | — |
| Gemini 4 Neon (high) × Antigravity | 100% | 73.81s | $0.20 | 通过 | 7.41× | 100% | provisional | — |
| Gemini 4 Neon (xhigh) × Antigravity | 100% | 127.19s | $0.35 | 通过 | 12.65× | 100% | provisional | — |
| Gemini Helium (high) × Antigravity | 100% | 38.69s | $0.08 | 通过 | 2.77× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex | 100% | 40.08s | $0.05 | 通过 | 1.85× | 100% | provisional | — |
| GPT-6.2 Sol (high) × Pi · neon-core | 100% | 151.06s | $0.05 | 通过 | 1.7× | 100% | provisional | — |
| GPT-6.3 Astra (high) × Codex | 100% | 24.98s | $0.13 | 通过 | 4.78× | 100% | provisional | — |
| Kuka-T (high) × Claude Code (Relay) | 100% | 16.77s | — | 通过 | — | 100% | provisional | — |
| MiniMax M4 (max) × Claude Code (Relay) | 100% | 51.3s | $0.03 | 通过 | 1× | 100% | provisional | — |
| Sprout Beta (max) × Claude Code (Relay) | 100% | 13.2s | — | 通过 | — | 100% | provisional | — |

## 代码探索 · 无人通过

无人通过 · 最高 64%，需人工核对

兼容性风险排查 · 只读追踪消息处理链，检查风险定位与并发测试范围。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 64% | 159.78s | $1.20 | 未通过 | 6.7× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | — | 480s | — | 超时 | — | 0% | N/A | — |
| Gemini 4 Neon (high) × Antigravity | 27% | 314.35s | $1.24 | 未通过 | 6.93× | 100% | provisional | — |
| Gemini 4 Neon (xhigh) × Antigravity | — | 480s | — | 超时 | — | 0% | N/A | — |
| Gemini Helium (high) × Antigravity | 27% | 101.59s | $0.32 | 未通过 | 1.77× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex | 18% | 153.94s | $0.24 | 未通过 | 1.33× | 100% | provisional | — |
| GPT-6.2 Sol (high) × Pi · neon-core | 9% | 177.72s | $0.18 | 未通过 | 1× | 100% | provisional | — |
| GPT-6.3 Astra (high) × Codex | 36% | 113.41s | $0.85 | 未通过 | 4.75× | 100% | provisional | — |
| Kuka-T (high) × Claude Code (Relay) | — | 480s | — | 超时 | — | 0% | N/A | — |
| MiniMax M4 (max) × Claude Code (Relay) | — | 480s | — | 超时 | — | 0% | N/A | — |
| Sprout Beta (max) × Claude Code (Relay) | 27% | 270.04s | — | 未通过 | — | 100% | provisional | — |

## 数据分析 · GPT-6.2 Sol (high) × Pi · neon-core

推荐 · 最快通过

订单对账 · 核对订单与退款，检查去重、缺报时段和差额计算。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 100% | 32.35s | $0.10 | 通过 | 4.81× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | — | 1.17s | — | 执行错误 | — | 0% | N/A | — |
| Gemini 4 Neon (high) × Antigravity | 100% | 121.88s | $0.32 | 通过 | 14.53× | 100% | provisional | — |
| Gemini 4 Neon (xhigh) × Antigravity | 100% | 204s | $0.54 | 通过 | 24.88× | 100% | provisional | — |
| Gemini Helium (high) × Antigravity | 100% | 55.66s | $0.11 | 通过 | 5.2× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex | 100% | 117.98s | $0.07 | 通过 | 3.01× | 100% | provisional | — |
| GPT-6.2 Sol (high) × Pi · neon-core | 100% | 16.2s | $0.02 | 通过 | 1× | 100% | provisional | — |
| GPT-6.3 Astra (high) × Codex | 100% | 54.3s | $0.12 | 通过 | 5.42× | 100% | provisional | — |
| Kuka-T (high) × Claude Code (Relay) | 100% | 61.03s | — | 通过 | — | 100% | provisional | — |
| MiniMax M4 (max) × Claude Code (Relay) | 100% | 148.37s | $0.05 | 通过 | 2.48× | 100% | provisional | — |
| Sprout Beta (max) × Claude Code (Relay) | 100% | 42.22s | — | 通过 | — | 100% | provisional | — |

## 故障排查 · Sprout Beta (max) × Claude Code (Relay)

推荐 · 最快通过

事故归因 · 结合日志和指标判断根因，检查反证和证据不足时的结论。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 100% | 17.46s | $0.05 | 通过 | 8.64× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 100% | 24.23s | $0.0063876 | 通过 | 1.03× | 100% | provisional | — |
| Gemini 4 Neon (high) × Antigravity | — | 240s | — | 超时 | — | 0% | N/A | — |
| Gemini 4 Neon (xhigh) × Antigravity | 100% | 90.06s | $0.23 | 通过 | 37.62× | 100% | provisional | — |
| Gemini Helium (high) × Antigravity | 100% | 35.79s | $0.06 | 通过 | 9.97× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex | 100% | 42.42s | $0.02 | 通过 | 3.26× | 100% | provisional | — |
| GPT-6.2 Sol (high) × Pi · neon-core | 100% | 15.81s | $0.01 | 通过 | 1.9× | 100% | provisional | — |
| GPT-6.3 Astra (high) × Codex | 100% | 41.27s | $0.06 | 通过 | 10.29× | 100% | provisional | — |
| Kuka-T (high) × Claude Code (Relay) | 100% | 23.32s | — | 通过 | — | 100% | provisional | — |
| MiniMax M4 (max) × Claude Code (Relay) | 100% | 14.31s | $0.0062049 | 通过 | 1× | 100% | provisional | — |
| Sprout Beta (max) × Claude Code (Relay) | 100% | 5.98s | — | 通过 | — | 100% | provisional | — |

## 架构设计 · 无人通过

无人通过 · 最高 14.37%，需人工核对

限流迁移方案 · 设计共享额度迁移，检查现状依据、灰度步骤和验收指标。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 14.37% | 81.75s | $0.21 | 未通过 | 13.51× | 100% | provisional | 红灯 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | — | 1.92s | — | 执行错误 | — | 0% | N/A | — |
| Gemini 4 Neon (high) × Antigravity | — | 185.51s | $0.47 | 未完成 | — | 0% | N/A | — |
| Gemini 4 Neon (xhigh) × Antigravity | 9.38% | 326.98s | $0.87 | 未通过 | 56.08× | 100% | provisional | 红灯 |
| Gemini Helium (high) × Antigravity | 9.38% | 104.31s | $0.18 | 未通过 | 11.62× | 100% | provisional | 红灯 |
| GPT-6.2 Sol (xhigh) × Codex | 9.38% | 54.91s | $0.04 | 未通过 | 2.63× | 100% | provisional | 红灯 |
| GPT-6.2 Sol (high) × Pi · neon-core | 9.38% | 15.35s | $0.02 | 未通过 | 1× | 100% | provisional | 红灯 |
| GPT-6.3 Astra (high) × Codex | 13.75% | 65.13s | $0.12 | 未通过 | 7.8× | 100% | provisional | 红灯 |
| Kuka-T (high) × Claude Code (Relay) | 9.38% | 67.88s | — | 未通过 | — | 100% | provisional | 红灯 |
| MiniMax M4 (max) × Claude Code (Relay) | — | 308.11s | $0.12 | 未完成 | — | 0% | N/A | — |
| Sprout Beta (max) × Claude Code (Relay) | 9.38% | 37.42s | — | 未通过 | — | 100% | provisional | 红灯 |

## 技术文档 · 无人通过

无人通过 · 最高 10%，需人工核对

复盘操作指南 · 编写值班复盘步骤，检查事实依据、脱敏要求与验收指标。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 10% | 26.85s | $0.07 | 未通过 | 2.3× | 100% | provisional | 红灯 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | — | 41.27s | $0.000868356 | 执行错误 | — | 0% | N/A | — |
| Gemini 4 Neon (high) × Antigravity | — | 153.01s | $0.39 | 未完成 | — | 0% | N/A | — |
| Gemini 4 Neon (xhigh) × Antigravity | 10% | 331.13s | $0.87 | 未通过 | 29.85× | 100% | provisional | 红灯 |
| Gemini Helium (high) × Antigravity | — | 71.06s | $0.13 | 未完成 | — | 0% | N/A | — |
| GPT-6.2 Sol (xhigh) × Codex | — | 40.47s | $0.04 | 未完成 | — | 0% | N/A | — |
| GPT-6.2 Sol (high) × Pi · neon-core | — | 14.9s | $0.01 | 未完成 | — | 0% | N/A | — |
| GPT-6.3 Astra (high) × Codex | 5% | 31.85s | $0.06 | 未通过 | 1.96× | 100% | provisional | 红灯 |
| Kuka-T (high) × Claude Code (Relay) | 5% | 216.94s | — | 未通过 | — | 100% | provisional | 红灯 |
| MiniMax M4 (max) × Claude Code (Relay) | 10% | 73.96s | $0.03 | 未通过 | 1× | 100% | provisional | 红灯 |
| Sprout Beta (max) × Claude Code (Relay) | 5% | 20.52s | — | 未通过 | — | 100% | provisional | 红灯 |

## 测试题说明

- 编码 · 并发更新修复 · 修复并发写入崩溃，检查数据竞争与空值处理。
- 代码评审 · 会话标识评审 · 核对会话标识规则，检查是否误报阻塞问题。
- 代码探索 · 兼容性风险排查 · 只读追踪消息处理链，检查风险定位与并发测试范围。
- 数据分析 · 订单对账 · 核对订单与退款，检查去重、缺报时段和差额计算。
- 故障排查 · 事故归因 · 结合日志和指标判断根因，检查反证和证据不足时的结论。
- 架构设计 · 限流迁移方案 · 设计共享额度迁移，检查现状依据、灰度步骤和验收指标。
- 技术文档 · 复盘操作指南 · 编写值班复盘步骤，检查事实依据、脱敏要求与验收指标。


## 成本与用量

按公开 API 基础档折算美元，DeepSeek 取峰时价，订阅同价，仅供比较，不代表实际账单。净输入不含缓存读取，输出已含思考用量。Antigravity（agy）缓存写入按输入价计，未报告的缓存写入按零计。费用含失败消耗，缺少其他用量或所需单价显示 —，合计不补零。模型未回报时采用计划型号。倍率按同组可排名组合的累计费用除以最低费用计算，使用未舍入金额。

编码 · $0.33 至 $2.41，代码评审 · $0.03 至 $0.35，代码探索 · $0.18 至 $1.24，数据分析 · $0.02 至 $0.54，故障排查 · $0.0062049 至 $0.23，架构设计 · $0.02 至 $0.87，技术文档 · $0.03 至 $0.87

公开单价 · 美元每百万 token

| 参评组合 | 输入 | 输出 | 缓存读 | 缓存写 |
| --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | $4.0 | $20.0 | $0.2 | $5.0 |
| GPT-6.3 Astra (high) × Codex | $8.0 | $40.0 | $0.4 | $10.0 |
| Gemini 4 Neon (high) × Antigravity | $3.0 | $15.0 | $0.15 | $3.0 |
| Gemini 4 Neon (xhigh) × Antigravity | $3.0 | $15.0 | $0.15 | $3.0 |
| GPT-6.2 Sol (high) × Pi · neon-core | $2.0 | $10.0 | $0.1 | $2.5 |
| Sprout Beta (max) × Claude Code (Relay) | — | — | — | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | $0.3 | $1.2 | $0.006 | $0.3 |
| MiniMax M4 (max) × Claude Code (Relay) | $0.8 | $3.1 | $0.05 | — |
| Gemini Helium (high) × Antigravity | $1.5 | $7.5 | $0.075 | $1.5 |
| GPT-6.2 Sol (xhigh) × Codex | $2.0 | $10.0 | $0.1 | $2.5 |
| Kuka-T (high) × Claude Code (Relay) | — | — | — | — |

14 题通过双校验，5 个执行器通过连通。111 条离线对照和 19 次连通尝试不参与排名。

## 避坑红灯

架构设计 · 组 1 · Claude Opus 5.6 (xhigh) × Claude Code；架构设计 · 组 1 · Gemini 4 Neon (xhigh) × Antigravity；架构设计 · 组 1 · Gemini Helium (high) × Antigravity；架构设计 · 组 1 · GPT-6.2 Sol (xhigh) × Codex；架构设计 · 组 1 · GPT-6.2 Sol (high) × Pi · neon-core；架构设计 · 组 1 · GPT-6.3 Astra (high) × Codex；架构设计 · 组 1 · Kuka-T (high) × Claude Code (Relay)；架构设计 · 组 1 · Sprout Beta (max) × Claude Code (Relay)；技术文档 · 组 1 · Claude Opus 5.6 (xhigh) × Claude Code；技术文档 · 组 1 · Gemini 4 Neon (xhigh) × Antigravity；技术文档 · 组 1 · GPT-6.3 Astra (high) × Codex；技术文档 · 组 1 · Kuka-T (high) × Claude Code (Relay)；技术文档 · 组 1 · MiniMax M4 (max) × Claude Code (Relay)；技术文档 · 组 1 · Sprout Beta (max) × Claude Code (Relay)。需人工复核并扩至至少 5 题复测。

质量与均时按题等权，未完成计零分。完成率低于 80% 标为 N/A，缺题或题版冲突标为 insufficient。同组才可比较。仅全部有效记录通过、完成率达标、无红灯和版本冲突的组合参与推荐。质量同分并列，优先推荐均时更短者。时间缺失时不推断最快。provisional 表示初步观察，少量样本和网络波动会影响结果。
