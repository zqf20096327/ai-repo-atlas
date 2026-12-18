# sky-valley/pi

⭐ 100 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/sky-valley/pi) · 组织维护

**pi 的纯 Go 移植：多提供商 LLM API 与编码 agent，无 Node.js**

将 pi（统一多提供商 LLM API、pi-agent-core agent 循环、pi-coding-agent CLI）移植为纯 Go 实现，无需 Node.js 运行时。包含四个模块：`ai`（多提供商消息/流式/工具类型与提供商注册）、`agent`（AgentLoop 与状态化 Agent）、`coding`（8 个内置编码工具、AGENTS.md/CLAUDE.md 上下文、JSONL 会话持久化）与 `pi` CLI（print 模式、交互 REPL、会话恢复）。另含 difftest 差分对照真实 pi 请求体验证一致性，及 SSH 远程执行环境模块。TUI、扩展运行时与部分提供商 wire API 尚未移植。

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

- 统一多提供商 LLM API：内置 Anthropic、OpenAI（Chat Completions + Responses）、Google 提供商
- agent 循环支持工具调用、steering/follow-up 队列、串行+并行工具执行
- 编码 agent 含 read/write/edit/bash/grep 等 8 个内置工具与 JSONL 会话持久化
- difftest 差分测试对照真实 pi 构建的 HTTP 请求体

## 适用场景

- 在 Go 技术栈中嵌入多提供商 LLM 调用与 agent 循环
- 构建不依赖 Node.js 的编码助手 CLI
- 以 SDK 方式为应用添加可持久化、可恢复的 agent 会话

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **A pure-Go (golang) port of pi** — the `@earendil-works/pi-ai`
> L22: |`agent`|`@earendil-works/pi-agent-core`|The agent runtime: low-level `AgentLoop`, the stateful `Agent` with tool c
> L23: |`coding`|`@earendil-works/pi-coding-agent`|The coding agent: the eight built-in tools (`read`, `write`, `edit`, `b

## 星数曲线

```mermaid
xychart-beta
    title "sky-valley/pi 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 88 --> 101
    line [89, 90, 91, 92, 94, 93, 94, 96, 97, 98, 99, 100, 100]
```

2026-11-19 89 → 2026-12-18 100（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f3cfa0a202e5` · [字段定义](../../DATASET.md)*
