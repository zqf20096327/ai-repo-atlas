# sky-valley/pi

⭐ 93 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/sky-valley/pi) · 个人维护

**pi 多供应商 LLM API 与编码代理的纯 Go 移植，面向 Go 团队**

将 Mario Zechner 的 pi（统一多供应商 LLM API、agent 循环、编码代理 CLI）移植为纯 Go 实现，无需 Node.js 运行时。按上游模块结构组织为 ai（统一 API 与供应商注册）、agent（AgentLoop/工具调用/steering 队列）、coding（8 个内置编码工具、AGENTS.md/CLAUDE.md 上下文、JSONL 会话持久化）与 pi CLI。内嵌 1,599 个模型目录，另有基于 SSH 的远程执行环境模块 env。未移植上游的交互式 TUI、扩展运行时及部分供应商 wire API，项目信任机制默认不扫描未信任项目的技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一多供应商流式协议与供应商注册：Anthropic/OpenAI/Google wire API 覆盖约 816 个目录模型
- agent 循环支持工具批处理、串行/并行执行、steering/follow-up 队列与 before/afterToolCall 钩子
- 内置 read/write/edit/bash/powershell/ls/find/grep 八个编码工具与 AGENTS.md/CLAUDE.md 上下文
- JSONL 会话持久化兼容 pi 磁盘格式，支持 resume/continue 与 compaction

## 适用场景

- Go 技术栈团队在无 Node.js 环境下运行 pi 编码代理
- 通过 SDK 把多供应商 LLM 会话嵌入自有应用
- 用 difftest 差分测试核验与上游 pi 的请求体一致性

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **A pure-Go (golang) port of pi** — the `@earendil-works/pi-ai`
> L22: |`agent`|`@earendil-works/pi-agent-core`|The agent runtime: low-level `AgentLoop`, the stateful `Agent` with tool c
> L23: |`coding`|`@earendil-works/pi-coding-agent`|The coding agent: the eight built-in tools (`read`, `write`, `edit`, `b

## 星数曲线

```mermaid
xychart-beta
    title "sky-valley/pi 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 79 --> 95
    line [80, 81, 83, 80, 88, 89, 90, 91, 92, 94, 93, 93]
```

2026-10-27 80 → 2026-11-29 93（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `194502edf061` · [字段定义](../../DATASET.md)*
