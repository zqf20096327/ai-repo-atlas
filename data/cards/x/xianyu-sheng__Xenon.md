# xianyu-sheng/Xenon

⭐ 74 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xianyu-sheng/Xenon) · [官网](https://github.com/xianyu-sheng/Xenon#readme) · 个人维护 · 中文 README

**AI 编程 Agent 的独立验证层：对照 Git 核查声明**

Xenon 定位为 AI 编程 Agent 的独立验证层：将 Agent 会话日志中的声明与 Git 工作区的实际改动对照，标记仍需复核的部分，按 matched/contradicted/out_of_scope 输出。提供两种使用方式：会话后用 Audit 核查外部 Agent（Claude Code、Codex、DeepSeek Harness、Pi、OpenHands、SWE-agent）日志，或作为 MCP 服务器在 Agent 回答前调用验证工具。验证全部不经过 LLM，由确定性检查完成；默认只读、fail-closed，git push 等破坏性命令需人工批准。README 标注为 research beta，称未在 SWE-bench 重新基准测试，勿用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对照 Git 工作区核查 Agent 声明，输出 matched/contradicted/out_of_scope
- 审计 6 种 Agent 的会话日志（Claude Code、Codex、DeepSeek Harness、Pi、OpenHands、SWE-agent）
- 以 MCP 服务器形式提供 xenon_verify/xenon_audit 等 5 个工具
- 验证不使用 LLM，由确定性检查与 append-only 账本完成

## 适用场景

- Agent 编码会话结束后核查声明的改动是否真实存在
- 在 Agent 回答完成前通过 MCP 验证其声明
- 通过 append-only 账本回放检查 Agent 每一步的证据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: **Xenon is an independent verification layer for AI coding agents.** It compares claimed changes with Git and flags
> L14: **Xenon is an independent verification layer for AI coding agents.** It compares claimed changes with Git and flags
> L64: > **The model proposes; the harness proves.** Xenon does not use an LLM judge or seven isomorphic engines. It keeps
> L177: Capability-wise the two are close: a terminal agent, multi-turn, tool calls, MCP, plan mode, approvals. If you wan

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/Xenon 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 54 --> 75
    line [55, 56, 57, 56, 70, 71, 73, 69, 71, 72, 73, 74, 74]
```

2026-12-03 55 → 2027-01-01 74（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b8663a1cdd16` · [字段定义](../../DATASET.md)*
