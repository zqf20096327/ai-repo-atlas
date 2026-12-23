# sky-valley/pi

⭐ 103 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sky-valley/pi) · 个人维护

**pi 多提供商 LLM API 与编码 Agent 的纯 Go 移植**

将 pi（统一多提供商 LLM API、agent 循环运行时与编码 Agent CLI）完整移植为惯用 Go，无需 Node.js 运行时。包含 ai（消息/工具/模型目录与 SSE 提供商实现）、agent（AgentLoop、工具调度、steering 队列）、coding（8 个内置编码工具、会话 JSONL 持久化、AGENTS.md 上下文）与 pi CLI（REPL、会话恢复）。面向 Go 技术栈的开发者，提供 SDK 门面以嵌入自有应用；TUI 与部分提供商 API 尚未移植。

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

- 统一多提供商 LLM API，内置 1,599 个聊天模型目录（42 提供商）
- Anthropic/OpenAI（双 API）/Google 提供商的 SSE 请求构造与解析
- Agent 循环运行时：顺序/并行工具执行、hooks、steering/follow-up 队列
- 编码 Agent 的 8 个内置工具与 JSONL 会话持久化、会话恢复

## 适用场景

- 在 Go 项目中嵌入多提供商 LLM 调用与 Agent 会话
- 在无 Node.js 环境运行 pi 式编码 Agent
- 通过 difftest 差分基准核验与上游 pi 的行为一致性

## 场景标签

`编码 Agent` `Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: |`ai`|`@earendil-works/pi-ai`|Unified multi-provider LLM API: message/content/tool/model types, the channel-based `
> L23: |`coding`|`@earendil-works/pi-coding-agent`|The coding agent: the eight built-in tools (`read`, `write`, `edit`, `b

## 星数曲线

```mermaid
xychart-beta
    title "sky-valley/pi 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 89 --> 104
    line [90, 91, 92, 94, 93, 94, 96, 97, 98, 99, 100, 101, 102, 103]
```

2026-11-24 90 → 2026-12-23 103（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `89d38dbfee7e` · [字段定义](../../DATASET.md)*
