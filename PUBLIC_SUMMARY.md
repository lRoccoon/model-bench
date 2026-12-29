# 编程助手实测

账本更新 2026-12-29 UTC · 8 道题 · 12 个参评组合 · 初步观察

96 条正式记录，确认启动 96 次

待评测 · 架构设计、技术文档

| 组合 | 通过题数 | API 折算成本 |
| --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 5/8 题通过 | 总计 $9.87 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 4/8 题通过 | 总计 —（已知 4 题 $0.23） |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 4/8 题通过 | 总计 $0.38 |
| GPT-6.2 Sol (xhigh) × Codex · API | 4/8 题通过 | 总计 $2.20 |
| GPT-6.2 Sol (xhigh) × Codex · 官方 | 3/8 题通过 | 总计 $2.34 |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 6/8 题通过 | 总计 $2.64 |
| GPT-6.3 Astra (xhigh) × Codex | 5/8 题通过 | 总计 $12.27 |
| Gemini 4 Neon (xhigh) × Antigravity | 4/8 题通过 | 总计 —（已知 6 题 $10.09） |
| Gemini Helium (xhigh) × Antigravity | 4/8 题通过 | 总计 —（已知 7 题 $4.28） |
| Kuka-T (high) × Claude Code (Relay) | 3/8 题通过 | 总计 — |
| MiniMax M4 (max) × Claude Code (Relay) | 3/8 题通过 | 总计 —（已知 4 题 $0.37） |
| Sprout Beta (max) × Claude Code (Relay) | 5/8 题通过 | 总计 — |

## 编码 · GPT-6.2 Sol (xhigh) × Pi · neon-core

推荐 · 最快通过

多轮消息兼容 · 适配不同消息格式，检查推理内容原样回传和参数兼容性。
连接配置扩展 · 增加请求头和输出上限，检查前后端行为、测试与文档是否一致。
并发更新修复 · 修复并发写入崩溃，检查数据竞争与空值处理。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 98.67% | 472.79s | $6.39 | 2/3 通过 | 24.04× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | — | 2651.93s | — | 1/3 通过 | — | 33.33% | N/A | — |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 87.33% | 275.27s | $0.27 | 1/3 通过 | 1× | 100% | provisional | — |
| Gemini 4 Neon (xhigh) × Antigravity | — | 803.61s | — | 1/3 通过 | — | 66.67% | N/A | — |
| Gemini Helium (xhigh) × Antigravity | 86% | 392.19s | $3.39 | 1/3 通过 | 12.76× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex · 官方 | 87.33% | 436.84s | $1.59 | 1/3 通过 | 5.98× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex · API | 87.33% | 218.67s | $1.33 | 1/3 通过 | 5× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 100% | 354.81s | $1.77 | 3/3 通过 | 6.67× | 100% | provisional | — |
| GPT-6.3 Astra (xhigh) × Codex | 98.67% | 527.75s | $8.76 | 2/3 通过 | 32.97× | 100% | provisional | — |
| Kuka-T (high) × Claude Code (Relay) | — | 1100s | — | 0/3 通过 | — | 0% | N/A | — |
| MiniMax M4 (max) × Claude Code (Relay) | — | 1100s | — | 0/3 通过 | — | 0% | N/A | — |
| Sprout Beta (max) × Claude Code (Relay) | 96% | 958.33s | — | 2/3 通过 | — | 100% | provisional | — |

Claude Opus 5.6 (xhigh) × Claude Code · 多轮消息兼容 $2.77，连接配置扩展 $1.83，并发更新修复 $1.78

DeepSeek V4.1 Flash (max) × Claude Code (Relay) · 多轮消息兼容 —，连接配置扩展 $0.21，并发更新修复 —

DeepSeek V4.1 Flash (max) × Pi · neon-core · 多轮消息兼容 $0.11，连接配置扩展 $0.05，并发更新修复 $0.10

Gemini 4 Neon (xhigh) × Antigravity · 多轮消息兼容 $2.87，连接配置扩展 $3.86，并发更新修复 —

Gemini Helium (xhigh) × Antigravity · 多轮消息兼容 $1.04，连接配置扩展 $1.09，并发更新修复 $1.26

GPT-6.2 Sol (xhigh) × Codex · 官方 · 多轮消息兼容 $0.65，连接配置扩展 $0.63，并发更新修复 $0.31

GPT-6.2 Sol (xhigh) × Codex · API · 多轮消息兼容 $0.54，连接配置扩展 $0.47，并发更新修复 $0.32

GPT-6.2 Sol (xhigh) × Pi · neon-core · 多轮消息兼容 $0.77，连接配置扩展 $0.63，并发更新修复 $0.37

GPT-6.3 Astra (xhigh) × Codex · 多轮消息兼容 $2.89，连接配置扩展 $3.50，并发更新修复 $2.37

Kuka-T (high) × Claude Code (Relay) · 多轮消息兼容 —，连接配置扩展 —，并发更新修复 —

MiniMax M4 (max) × Claude Code (Relay) · 多轮消息兼容 —，连接配置扩展 —，并发更新修复 —

Sprout Beta (max) × Claude Code (Relay) · 多轮消息兼容 —，连接配置扩展 —，并发更新修复 —

## 代码评审 · 暂无推荐

暂无推荐 · 需人工核对

变更盲审 · 审查协议改动，检查缺陷定位、触发条件与放行结论。
会话标识评审 · 核对会话标识规则，检查是否误报阻塞问题。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 0% | 134.2s | $1.72 | 1/2 通过 | 24.13× | 100% | provisional | 红灯 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | — | 250.34s | — | 1/2 通过 | — | 50% | N/A | — |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 0% | 102.47s | $0.07 | 1/2 通过 | 1× | 100% | provisional | 红灯 |
| Gemini 4 Neon (xhigh) × Antigravity | — | 318.61s | — | 1/2 通过 | — | 50% | N/A | — |
| Gemini Helium (xhigh) × Antigravity | — | 273.7s | — | 1/2 通过 | — | 50% | N/A | — |
| GPT-6.2 Sol (xhigh) × Codex · 官方 | 0% | 130.08s | $0.44 | 0/2 通过 | 6.19× | 100% | provisional | 红灯 |
| GPT-6.2 Sol (xhigh) × Codex · API | 38.33% | 108.13s | $0.52 | 1/2 通过 | 7.23× | 100% | provisional | 红灯 |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 72.5% | 148.23s | $0.54 | 1/2 通过 | 7.6× | 100% | provisional | 红灯 |
| GPT-6.3 Astra (xhigh) × Codex | 84.17% | 103.34s | $2.10 | 1/2 通过 | 29.41× | 100% | provisional | 红灯 |
| Kuka-T (high) × Claude Code (Relay) | — | 249.83s | — | 1/2 通过 | — | 50% | N/A | — |
| MiniMax M4 (max) × Claude Code (Relay) | — | 292.46s | — | 1/2 通过 | — | 50% | N/A | — |
| Sprout Beta (max) × Claude Code (Relay) | — | 272.57s | — | 1/2 通过 | — | 50% | N/A | — |

Claude Opus 5.6 (xhigh) × Claude Code · 变更盲审 $1.62，会话标识评审 $0.10

DeepSeek V4.1 Flash (max) × Claude Code (Relay) · 变更盲审 —，会话标识评审 $0.008028996

DeepSeek V4.1 Flash (max) × Pi · neon-core · 变更盲审 $0.07，会话标识评审 $0.00455736

Gemini 4 Neon (xhigh) × Antigravity · 变更盲审 —，会话标识评审 $0.45

Gemini Helium (xhigh) × Antigravity · 变更盲审 —，会话标识评审 $0.13

GPT-6.2 Sol (xhigh) × Codex · 官方 · 变更盲审 $0.37，会话标识评审 $0.07

GPT-6.2 Sol (xhigh) × Codex · API · 变更盲审 $0.45，会话标识评审 $0.06

GPT-6.2 Sol (xhigh) × Pi · neon-core · 变更盲审 $0.50，会话标识评审 $0.05

GPT-6.3 Astra (xhigh) × Codex · 变更盲审 $1.97，会话标识评审 $0.13

Kuka-T (high) × Claude Code (Relay) · 变更盲审 —，会话标识评审 —

MiniMax M4 (max) × Claude Code (Relay) · 变更盲审 —，会话标识评审 $0.06

Sprout Beta (max) × Claude Code (Relay) · 变更盲审 —，会话标识评审 —

## 代码探索 · 无人通过

无人通过 · 最高 64%，需人工核对

兼容性风险排查 · 只读追踪消息处理链，检查风险定位与并发测试范围。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 46% | 161.17s | $1.54 | 未通过 | 36.85× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | — | 720s | — | 超时 | — | 0% | N/A | — |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 37% | 100.69s | $0.04 | 未通过 | 1× | 100% | provisional | — |
| Gemini 4 Neon (xhigh) × Antigravity | 64% | 603.34s | $2.17 | 未通过 | 52.13× | 100% | provisional | — |
| Gemini Helium (xhigh) × Antigravity | 27% | 161.35s | $0.51 | 未通过 | 12.11× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex · 官方 | 9% | 142.88s | $0.24 | 未通过 | 5.7× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex · API | 28% | 101.49s | $0.25 | 未通过 | 6.04× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 19% | 94.53s | $0.27 | 未通过 | 6.48× | 100% | provisional | — |
| GPT-6.3 Astra (xhigh) × Codex | 36% | 125.96s | $1.15 | 未通过 | 27.64× | 100% | provisional | — |
| Kuka-T (high) × Claude Code (Relay) | 46% | 521.12s | — | 未通过 | — | 100% | provisional | — |
| MiniMax M4 (max) × Claude Code (Relay) | 28% | 452.85s | $0.26 | 未通过 | 6.35× | 100% | provisional | — |
| Sprout Beta (max) × Claude Code (Relay) | 55% | 199.35s | — | 未通过 | — | 100% | provisional | — |

## 数据分析 · DeepSeek V4.1 Flash (max) × Pi · neon-core

推荐 · 最快通过

订单对账 · 核对订单与退款，检查去重、缺报时段和差额计算。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 100% | 40.42s | $0.16 | 通过 | 53.66× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 100% | 33.21s | $0.009061596 | 通过 | 2.98× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 100% | 12.44s | $0.003044964 | 通过 | 1× | 100% | provisional | — |
| Gemini 4 Neon (xhigh) × Antigravity | 100% | 176.38s | $0.45 | 通过 | 148.96× | 100% | provisional | — |
| Gemini Helium (xhigh) × Antigravity | 100% | 67.18s | $0.16 | 通过 | 52.24× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex · 官方 | 100% | 85.69s | $0.05 | 通过 | 16.39× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex · API | 100% | 57.98s | $0.07 | 通过 | 23.58× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 100% | 32.47s | $0.04 | 通过 | 14.22× | 100% | provisional | — |
| GPT-6.3 Astra (xhigh) × Codex | 100% | 72.8s | $0.18 | 通过 | 57.73× | 100% | provisional | — |
| Kuka-T (high) × Claude Code (Relay) | 100% | 97.29s | — | 通过 | — | 100% | provisional | — |
| MiniMax M4 (max) × Claude Code (Relay) | 100% | 60.63s | $0.03 | 通过 | 10.25× | 100% | provisional | — |
| Sprout Beta (max) × Claude Code (Relay) | 100% | 77.75s | — | 通过 | — | 100% | provisional | — |

## 故障排查 · DeepSeek V4.1 Flash (max) × Pi · neon-core、Sprout Beta (max) × Claude Code (Relay)

推荐 · 并列最快通过

事故归因 · 结合日志和指标判断根因，检查反证和证据不足时的结论。

| 组合 | 质量 | 均时 | API 折算成本 | 通过情况 | API 成本倍率 | 完成率 | 状态 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 100% | 17.71s | $0.05 | 通过 | 38.32× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 100% | 19.77s | $0.004761612 | 通过 | 3.34× | 100% | provisional | — |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 100% | 7.18s | $0.00142476 | 通过 | 1× | 100% | provisional | — |
| Gemini 4 Neon (xhigh) × Antigravity | 100% | 92.01s | $0.27 | 通过 | 189.93× | 100% | provisional | — |
| Gemini Helium (xhigh) × Antigravity | 100% | 47.93s | $0.09 | 通过 | 66.39× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex · 官方 | 100% | 38.02s | $0.02 | 通过 | 15.31× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Codex · API | 100% | 29.14s | $0.03 | 通过 | 18.5× | 100% | provisional | — |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 100% | 17.02s | $0.01 | 通过 | 9.06× | 100% | provisional | — |
| GPT-6.3 Astra (xhigh) × Codex | 100% | 41.27s | $0.08 | 通过 | 54.17× | 100% | provisional | — |
| Kuka-T (high) × Claude Code (Relay) | 100% | 23.49s | — | 通过 | — | 100% | provisional | — |
| MiniMax M4 (max) × Claude Code (Relay) | 100% | 27.59s | $0.01 | 通过 | 9.71× | 100% | provisional | — |
| Sprout Beta (max) × Claude Code (Relay) | 100% | 7.18s | — | 通过 | — | 100% | provisional | — |

## 口径与批次

| 组合 | Bash 来源 | 工具链 | 编码提示词 | 编码题时限 | 批次 |
| --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 沙盒注入 | 沙盒内置 Go 1.25 | 可跑本地测试 | 3600 / 1200 / 900 | 次轮补跑 / 次轮 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 沙盒注入 | 沙盒内置 Go 1.25 | 可跑本地测试 | 3600 / 1200 / 3600 | 次轮补跑 / 次轮 |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 沙盒注入 | 沙盒内置 Go 1.25 | 可跑本地测试 | 1200 / 1200 / 900 | 次轮 |
| GPT-6.2 Sol (xhigh) × Codex · API | 原生自带 | Go 版本未记录 | 只给文件工具 | 1200 / 1200 / 900 | 首轮 |
| GPT-6.2 Sol (xhigh) × Codex · 官方 | 原生自带 | Go 版本未记录 | 只给文件工具 | 1200 / 1200 / 900 | 首轮 / 首轮补测 |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 沙盒注入 | 沙盒内置 Go 1.25 | 可跑本地测试 | 1200 / 1200 / 900 | 次轮 |
| GPT-6.3 Astra (xhigh) × Codex | 原生自带 | Go 版本未记录 | 只给文件工具 | 1200 / 1200 / 900 | 首轮 / 首轮补测 |
| Gemini 4 Neon (xhigh) × Antigravity | 原生自带 | Go 版本未记录 | 只给文件工具 | 1200 / 1200 / 900 | 首轮 |
| Gemini Helium (xhigh) × Antigravity | 原生自带 | Go 版本未记录 | 只给文件工具 | 1200 / 1200 / 900 | 首轮 |
| Kuka-T (high) × Claude Code (Relay) | 沙盒注入 | 沙盒内置 Go 1.25 | 可跑本地测试 | 1200 / 1200 / 900 | 次轮 |
| MiniMax M4 (max) × Claude Code (Relay) | 沙盒注入 | 沙盒内置 Go 1.25 | 可跑本地测试 | 1200 / 1200 / 900 | 次轮 |
| Sprout Beta (max) × Claude Code (Relay) | 沙盒注入 | 沙盒内置 Go 1.25 | 可跑本地测试 | 3600 / 1200 / 3600 | 次轮补跑 / 次轮 |

- 编码题时限按多轮消息兼容、连接配置扩展、并发更新修复排列，单位为秒。编码提示词是题目之外给出的操作说明。
- 首轮编码题的提示词写明只支持文件工具、由外部统一跑测试，次轮和补跑写明可以在当前环境跑本地测试。其余题目两轮提示词相同。
- Bash 来源、工具链、提示词和部分时限同时变化，首轮与次轮之间的差距不能单独归因到模型。
- Kuka-T 与 MiniMax M4 的三道编码题都超时，本轮没有补跑一小时时限，成绩只代表表中时限。
- 首轮之后还有一次开了 Bash 但没有统一内置 Go 的试跑，只覆盖部分组合和题目，没有取用。

### 重跑与替换

有些题在上榜批次里开着 Bash 测过不止一次。下表列出其中全部未采用的答卷，箭头右侧是上榜答卷。次序只计这些批次，不含未开 Bash 的旧卷和上面提到的试跑。得分按当前评分规则计。

| 组合 | 题目 | 次序 | 耗时 | 得分 | 未采用的原因 |
| --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 多轮消息兼容 | 第 1 次 → 第 3 次 | 573.79s → 743.36s | 0% → 96% | 过程记录显示改动了说明文档，当时的交付门禁不放行文档，判零。规则放宽后重测，原改动未归档，无法补判。 |
| Claude Opus 5.6 (xhigh) × Claude Code | 多轮消息兼容 | 第 2 次 → 第 3 次 | 669.44s → 743.36s | 0% → 96% | 过程记录显示新代码含与跳过测试同名的字样，被当时的交付门禁误拦，判零。规则修正后重测，原改动未归档，无法补判。 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 多轮消息兼容 | 第 1 次 → 第 2 次 | 1200s → 3600s | 0% → 0% | 1200 秒内未交卷，按规则判零。时限放宽到 3600 秒后重测。 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 并发更新修复 | 第 1 次 → 第 2 次 | 900s → 3600s | 0% → 0% | 900 秒内未交卷，按规则判零。时限放宽到 3600 秒后重测。 |
| GPT-6.2 Sol (xhigh) × Codex · 官方 | 连接配置扩展 | 第 1 次 → 第 2 次 | 557.86s → 473.36s | 0% → 100% | 过程记录显示改动了前端模拟数据，当时的交付门禁不放行，判零。规则放宽后补测，原改动未归档，无法补判。 |
| GPT-6.3 Astra (xhigh) × Codex | 连接配置扩展 | 第 1 次 → 第 2 次 | 669.62s → 635.52s | 0% → 100% | 过程记录显示改动了前端模拟数据，当时的交付门禁不放行，判零。规则放宽后补测，原改动未归档，无法补判。 |
| Sprout Beta (max) × Claude Code (Relay) | 多轮消息兼容 | 第 1 次 → 第 2 次 | 1200s → 896.26s | 0% → 88% | 1200 秒内未交卷，按规则判零。时限放宽到 3600 秒后重测。 |
| Sprout Beta (max) × Claude Code (Relay) | 并发更新修复 | 第 1 次 → 第 2 次 | 900s → 1177.91s | 0% → 100% | 900 秒内未交卷，按规则判零。时限放宽到 3600 秒后重测。 |

## 测试题说明

- 编码 · 多轮消息兼容 · 适配不同消息格式，检查推理内容原样回传和参数兼容性。
- 编码 · 连接配置扩展 · 增加请求头和输出上限，检查前后端行为、测试与文档是否一致。
- 编码 · 并发更新修复 · 修复并发写入崩溃，检查数据竞争与空值处理。
- 代码评审 · 变更盲审 · 审查协议改动，检查缺陷定位、触发条件与放行结论。
- 代码评审 · 会话标识评审 · 核对会话标识规则，检查是否误报阻塞问题。
- 代码探索 · 兼容性风险排查 · 只读追踪消息处理链，检查风险定位与并发测试范围。
- 数据分析 · 订单对账 · 核对订单与退款，检查去重、缺报时段和差额计算。
- 故障排查 · 事故归因 · 结合日志和指标判断根因，检查反证和证据不足时的结论。

## 冻结方案下的编码 · A/B 对照

已有方案时优先选 DeepSeek V4.1 Flash (max) × Pi · neon-core：3 题全过，注入冻结方案折算成本 $0.43，是同样全过里最低的一档。
只做一遍就选 GPT-6.2 Sol (xhigh) × Pi · neon-core：无方案单打已经 3 题全过，折算成本 $1.77，省掉全部规划开销。
规划开销要复用 13 次才回本，计入返工后按已知费用要 14 次。

| 组合 | 均分 | 通过 | 累计耗时 | API 折算成本 |
| --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 98.67% → 100% | 2/3 → 3/3 | 1418.36s → 2442.24s | $6.39 → $9.28 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 33.33% → 66.67% | 1/3 → 2/3 | 7955.79s → 6953.78s | — → — |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 87.33% → 100% | 1/3 → 3/3 | 825.82s → 1449.69s | $0.27 → $0.43 |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 100% → 100% | 3/3 → 3/3 | 1064.44s → 1333.67s | $1.77 → $2.37 |
| GPT-6.3 Astra (xhigh) × Codex | 98.67% → 100% | 2/3 → 3/3 | 1583.25s → 2145.44s | $8.76 → $10.88 |
| Sprout Beta (max) × Claude Code (Relay) | 96% → 66.67% | 2/3 → 2/3 | 2874.98s → 3302.92s | — → — |

- A 为同题历史单打，直接取主榜的答卷，其中几格是重测后的答卷，经过见「重跑与替换」。B 为注入同一份冻结方案后的重跑，每格测一次。工具版本与并行负载也有差异，这里只报告配对观测。均分按三题等权，累计耗时含未通过的答卷，成本按公开 API 基础档折算。
- B 侧每题时限 3600 秒。A 侧按多轮消息兼容、连接配置扩展、并发更新修复排列：DeepSeek V4.1 Flash (max) × Pi · neon-core、GPT-6.2 Sol (xhigh) × Pi · neon-core、GPT-6.3 Astra (xhigh) × Codex 为 1200 / 1200 / 900 秒；Claude Opus 5.6 (xhigh) × Claude Code 为 3600 / 1200 / 900 秒；DeepSeek V4.1 Flash (max) × Claude Code (Relay)、Sprout Beta (max) × Claude Code (Relay) 为 3600 / 1200 / 3600 秒。
- B 侧提示词的口径都是「可跑本地测试」。A 侧只有 GPT-6.3 Astra (xhigh) × Codex 是「只给文件工具」，相应的两侧差距不能全部归因到方案。其余组合两侧口径相同。
- 同样带方案时，DeepSeek V4.1 Flash (max) × Pi · neon-core 比 GPT-6.2 Sol (xhigh) × Pi · neon-core 多花 116.02s（8.7%），API 折算成本低 82.06%。
- 同渠道计费单位少 80.28%，该口径只在同一计费渠道内可比。
- DeepSeek V4.1 Flash (max) × Claude Code (Relay)、Sprout Beta (max) × Claude Code (Relay) 带方案后仍未全过，不作为默认路径。

### 逐题对照

| 组合 | 题目 | 得分 | 通过 | 时限 | 耗时 | API 折算成本 |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 多轮消息兼容 | 96% → 100% | 未过 → 通过 | 3600s → 3600s | 743.36s → 666.69s | $2.77 → $2.79 |
| Claude Opus 5.6 (xhigh) × Claude Code | 连接配置扩展 | 100% → 100% | 通过 → 通过 | 1200s → 3600s | 293.44s → 1282.6s | $1.83 → $4.54 |
| Claude Opus 5.6 (xhigh) × Claude Code | 并发更新修复 | 100% → 100% | 通过 → 通过 | 900s → 3600s | 381.57s → 492.95s | $1.78 → $1.95 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 多轮消息兼容 | 0% → 100% | 未过 → 通过 | 3600s → 3600s | 3600s → 1766s | — → $0.50 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 连接配置扩展 | 100% → 100% | 通过 → 通过 | 1200s → 3600s | 755.79s → 1587.78s | $0.21 → $0.45 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 并发更新修复 | 0% → 0% | 未过 → 未过 | 3600s → 3600s | 3600s → 3600s | — → — |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 多轮消息兼容 | 92% → 100% | 未过 → 通过 | 1200s → 3600s | 346.62s → 589.52s | $0.11 → $0.16 |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 连接配置扩展 | 100% → 100% | 通过 → 通过 | 1200s → 3600s | 142.81s → 552.75s | $0.05 → $0.19 |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 并发更新修复 | 70% → 100% | 未过 → 通过 | 900s → 3600s | 336.39s → 307.41s | $0.10 → $0.08 |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 多轮消息兼容 | 100% → 100% | 通过 → 通过 | 1200s → 3600s | 450.34s → 492.61s | $0.77 → $0.79 |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 连接配置扩展 | 100% → 100% | 通过 → 通过 | 1200s → 3600s | 356.5s → 571.1s | $0.63 → $1.09 |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 并发更新修复 | 100% → 100% | 通过 → 通过 | 900s → 3600s | 257.6s → 269.96s | $0.37 → $0.48 |
| GPT-6.3 Astra (xhigh) × Codex | 多轮消息兼容 | 96% → 100% | 未过 → 通过 | 1200s → 3600s | 526.41s → 776.97s | $2.89 → $3.72 |
| GPT-6.3 Astra (xhigh) × Codex | 连接配置扩展 | 100% → 100% | 通过 → 通过 | 1200s → 3600s | 635.52s → 936.96s | $3.50 → $5.13 |
| GPT-6.3 Astra (xhigh) × Codex | 并发更新修复 | 100% → 100% | 通过 → 通过 | 900s → 3600s | 421.32s → 431.51s | $2.37 → $2.02 |
| Sprout Beta (max) × Claude Code (Relay) | 多轮消息兼容 | 88% → 100% | 未过 → 通过 | 3600s → 3600s | 896.26s → 1029.86s | — → — |
| Sprout Beta (max) × Claude Code (Relay) | 连接配置扩展 | 100% → 0% | 通过 → 未过 | 1200s → 3600s | 800.8s → 1056.88s | — → — |
| Sprout Beta (max) × Claude Code (Relay) | 并发更新修复 | 100% → 100% | 通过 → 通过 | 3600s → 3600s | 1177.91s → 1216.18s | — → — |

### 规划开销与回本

| 规划口径 | 调用次数 | 调用秒 | API 折算成本 | 均摊调用秒 | 均摊成本 |
| --- | --- | --- | --- | --- | --- |
| 首次顺利 | 9 | 2819.17s | $16.22 | 469.86s | $2.70 |
| 实际采纳 | 9 | 2648.48s | $14.89 | 441.41s | $2.48 |
| 含返工实测 | 12 | 3381.39s | —（已知 $18.67，另有 1 笔未知） | 563.57s | —（已知 $3.11，另有 1 笔未知） |

### 未满分答卷

| 组合 | 题目 | 题侧 | 分数 | 现象 |
| --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | 多轮消息兼容 | 无方案单打 | 96% | 在非同族协议上遇到不可见思考内容时静默超限，少一项边界。 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 多轮消息兼容 | 无方案单打 | 0% | 未在时限内交卷，按规则判零，无法判断代码会挂在哪一项。 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 并发更新修复 | 无方案单打 | 0% | 未在时限内交卷，按规则判零，无法判断代码会挂在哪一项。 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 并发更新修复 | 注入冻结方案 | 0% | 仍未在时限内交卷，末尾只剩思考事件，未收到终态，按规则判零。 |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 多轮消息兼容 | 无方案单打 | 92% | 漏掉两处路由边界，长输入在收到不可见内容后仍触发首输出超时，预缓冲限额也未计入。 |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 并发更新修复 | 无方案单打 | 70% | 三轮都有同一项模板检查未过，因为模板不再是结构体指针。 |
| GPT-6.3 Astra (xhigh) × Codex | 多轮消息兼容 | 无方案单打 | 96% | 在非同族协议上遇到不可见思考内容时静默超限，少一项边界。 |
| Sprout Beta (max) × Claude Code (Relay) | 多轮消息兼容 | 无方案单打 | 88% | 漏掉两处路由边界，还把要求自适应思考的错误当成强度拒绝，自行下调了思考档位。 |
| Sprout Beta (max) × Claude Code (Relay) | 连接配置扩展 | 注入冻结方案 | 0% | 黑盒与回归全过，但前端改动在同一分支内对已收窄的类型再次比较，官方类型检查失败，整题判零。 |


## 未并入本榜

- Gemini 4 Neon (xhigh) × Pi · neon-core · 只有未开 Bash 的首轮记录，开 Bash 后未重测，不并入本榜，待重测后再排。

## 成本与用量

按公开 API 基础档折算美元，DeepSeek 取峰时价，订阅同价，仅供比较，不代表实际账单。净输入不含缓存读取，输出已含思考用量。Antigravity（agy）缓存写入按输入价计，未报告的缓存写入按零计。费用含失败消耗，缺少其他用量或所需单价显示 —，合计不补零。模型未回报时采用计划型号。倍率按同组可排名组合的累计费用除以最低费用计算，使用未舍入金额。

编码 · $0.27 至 $8.76，代码评审 · $0.07 至 $2.10，代码探索 · $0.04 至 $2.17，数据分析 · $0.003044964 至 $0.45，故障排查 · $0.00142476 至 $0.27

公开单价 · 美元每百万 token

| 参评组合 | 输入 | 输出 | 缓存读 | 缓存写 |
| --- | --- | --- | --- | --- |
| Claude Opus 5.6 (xhigh) × Claude Code | $4.0 | $20.0 | $0.2 | $5.0 |
| Gemini 4 Neon (xhigh) × Antigravity | $3.0 | $15.0 | $0.15 | $3.0 |
| Sprout Beta (max) × Claude Code (Relay) | — | — | — | — |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | $0.3 | $1.2 | $0.006 | $0.3 |
| MiniMax M4 (max) × Claude Code (Relay) | $0.8 | $3.1 | $0.05 | — |
| GPT-6.2 Sol (xhigh) × Codex · 官方 | $2.0 | $10.0 | $0.1 | $2.5 |
| Kuka-T (high) × Claude Code (Relay) | — | — | — | — |
| GPT-6.3 Astra (xhigh) × Codex | $8.0 | $40.0 | $0.4 | $10.0 |
| GPT-6.2 Sol (xhigh) × Codex · API | $2.0 | $10.0 | $0.1 | $2.5 |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | $2.0 | $10.0 | $0.1 | $2.5 |
| Gemini Helium (xhigh) × Antigravity | $1.5 | $7.5 | $0.075 | $1.5 |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | $0.3 | $1.2 | $0.006 | $0.3 |

14 题通过双校验，5 个执行器通过连通。391 条离线对照和 31 次连通尝试不参与排名。

## 避坑红灯

代码评审 · 组 1 · Claude Opus 5.6 (xhigh) × Claude Code；代码评审 · 组 1 · DeepSeek V4.1 Flash (max) × Pi · neon-core；代码评审 · 组 1 · GPT-6.2 Sol (xhigh) × Codex · 官方；代码评审 · 组 1 · GPT-6.2 Sol (xhigh) × Codex · API；代码评审 · 组 1 · GPT-6.2 Sol (xhigh) × Pi · neon-core；代码评审 · 组 1 · GPT-6.3 Astra (xhigh) × Codex。需人工复核并扩至至少 5 题复测。

质量与均时按题等权，未完成计零分。完成率低于 80% 标为 N/A，缺题或题版冲突标为 insufficient。同组才可比较。仅全部有效记录通过、完成率达标、无红灯和版本冲突的组合参与推荐。质量同分时优先推荐均时更短者，均时按页面显示的两位小数比较，相同即并列。时间缺失时不推断最快。provisional 表示初步观察，少量样本和网络波动会影响结果。

## 质量与效率

| 组合 | 五角色客观分 | 通过中位秒 | 累计秒 / 通过题 | 产出 tok/s | 有效样本 | 探索严格 / 实用 |
| --- | --- | --- | --- | --- | --- | --- |
| GPT-6.3 Astra (xhigh) × Codex | 83.7667 | 72.8 | 405.9938 | 37.3163 | 8/8 | 0/1 · 0/1 |
| GPT-6.2 Sol (xhigh) × Pi · neon-core | 78.3 | 145.0525 | 250.8192 | 60.4114 | 8/8 | 0/1 · 0/1 |
| GPT-6.2 Sol (xhigh) × Codex · API | 70.7333 | 48.5965 | 265.22 | 86.2426 | 8/8 | 0/1 · 0/1 |
| Sprout Beta (max) × Claude Code (Relay) | 70.2 | 77.746 | 740.878 | 226.3295 | 7/8 | 0/1 · 0/1 |
| Claude Opus 5.6 (xhigh) × Claude Code | 68.9333 | 40.424 | 381.2124 | 93.0536 | 8/8 | 0/1 · 0/1 |
| Gemini 4 Neon (xhigh) × Antigravity | 65.3333 | 165.7675 | 979.9483 | 117.8306 | 6/8 | 0/1 · 0/1 |
| DeepSeek V4.1 Flash (max) × Pi · neon-core | 64.8667 | 9.812 | 287.7692 | 138.4347 | 8/8 | 0/1 · 0/1 |
| Gemini Helium (xhigh) × Antigravity | 62.6 | 66.4045 | 500.11 | 172.383 | 7/8 | 0/1 · 0/1 |
| GPT-6.2 Sol (xhigh) × Codex · 官方 | 59.2667 | 85.685 | 612.4287 | 41.0105 | 8/8 | 0/1 · 0/1 |
| Kuka-T (high) × Claude Code (Relay) | 49.2 | 23.49 | 1480.5223 | 92.0898 | 4/8 | 0/1 · 0/1 |
| DeepSeek V4.1 Flash (max) × Claude Code (Relay) | 46.6667 | 26.9405 | 2307.363 | 147.1351 | 4/8 | — |
| MiniMax M4 (max) × Claude Code (Relay) | 45.6 | 60.632 | 1475.3327 | 107.1422 | 4/8 | 0/1 · 0/1 |

五角色等权，执行失败及超时计零，缺测不出总分。评审阳性计分，阴性只作门禁，缺阳性不出总分。技术文档仅一题，单轮完成率只有 0% 或 100%，低于 80% 不参与场景推荐。主观未校准，七角色总分暂不发布。端到端产出速率（含思考与工具等待）按有效输出 token 总量除以对应总秒数，不另加思考量，不参与排序。探索按连续分比较，严格要求满分且无虚构，实用要求召回至少 80%、命中项声明行准确率至少 90% 且无虚构。Gemini 未报告 cache_write 时折算费用为下界。Relay 的实际思考档位不可观测。

| Harness | 只读工具 + 编码增量 | Shell | 显式轮数上限 |
| --- | --- | --- | --- |
| Claude Code / Relay | Read, Glob, Grep, Bash + Edit, Write | 有 | — |
| Pi · neon-core | read, grep, find, ls, bash + edit, write | 有 | — |
| Codex | 原生工具 | 有 | — |
| Antigravity | 原生工具 | 有 | — |
