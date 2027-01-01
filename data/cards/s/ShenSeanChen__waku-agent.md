# ShenSeanChen/waku-agent

⭐ 2,564 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ShenSeanChen/waku-agent) · [官网](https://waku.one/gh) · 个人维护 · 中文 README

**可自有代码的本地优先个人 AI 助手框架：循环/记忆/评测/常驻**

以 Python 包发布的开源 agent harness，五个支柱：Harness、约 95 行的 Loop、三类记忆（语义/情景/程序性，含记忆门槛与整合）、评测（确定性测试与 LLM-as-judge 加发布门）、常驻层（事件收件箱、定时器、审批、outbox）。本地优先，记忆为单个 SQLite 文件；终端、仪表盘、Telegram/Discord/WhatsApp 网关接入；托管版 agent.waku.one 为邀请制预览，代码置于 Elastic License 下。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 95 行纯 Python 的主循环，代码可逐步阅读
- 语义+情景+程序性三类记忆，含是否记忆门槛与整合通道
- 内置确定性测试与 LLM-as-judge 双评测及发布门
- 事件先落盘的常驻层：waku serve 响应消息与定时器

## 适用场景

- 在笔记本上运行一个可读、可改的个人助手
- 把团队记忆接入 Slack 中的共享 agent
- 作为学习 agent 循环与记忆设计的代码教材
- 为 agent 建立确定性+LLM 评审的评测流程

## 场景标签

`Agent 框架` `AI 助手` `模型评测` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Meet **Waku** — a local-first personal assistant that shows the five pillars behind every
> L8: serious agent: **Harness · Loop · Memory · Eval/LLM-Ops · Always-on**. No frameworks hiding the good parts.
> L115: |**Eval / LLM-Ops**|deterministic tests and LLM-as-judge side by side, a release gate, a trace for every turn|eval

## 星数曲线

```mermaid
xychart-beta
    title "ShenSeanChen/waku-agent 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2343 --> 2584
    line [2363, 2376, 2385, 2395, 2407, 2415, 2429, 2433, 2434, 2435, 2438, 2443, 2446, 2464, 2479, 2492, 2500, 2507, 2509, 2516, 2518, 2522, 2530, 2533, 2552, 2556, 2564]
```

2026-12-03 2,363 → 2027-01-01 2,564（+201）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0e660e20c354` · [字段定义](../../DATASET.md)*
