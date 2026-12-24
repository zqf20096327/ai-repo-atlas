# 100yenadmin/hermes-plan-mode

⭐ 1,281 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/100yenadmin/hermes-plan-mode) · 个人维护

**Hermes Agent 的计划模式插件：批准前锁定编辑工具**

一个为 Hermes Agent 提供强制计划模式的插件：启用后 agent 只能使用只读工具探索代码并撰写 Markdown 计划，文件写入、终端、代码执行、子 agent 与 MCP 工具在 pre_tool_call 钩子处被拦截，直到用户批准计划后才在同一轮内执行。支持批准卡片、逐文件审查、todo 进度跟踪，并在 CLI/TUI/Desktop 及 Telegram、Slack、Discord 等消息平台呈现进度卡。依赖 Hermes ≥0.21.3，无 API key 与额外依赖；其 Codex app-server 运行时与后台侧 agent 不受拦截。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 批准前只放行只读工具，在 pre_tool_call 钩子处拦截写入/终端/子 agent/MCP 调用
- 计划批准卡片：自动接受编辑、逐文件审查或继续规划，计划变更后需重新批准
- 在 CLI、TUI、Desktop 与 Telegram、Slack、Discord 等平台展示实时进度卡
- 默认禁止计划执行期间的 git commit/push，除非用户要求

## 适用场景

- 让 Hermes agent 在改代码前先出计划并经我批准
- 逐文件审查 agent 的每次写入再放行
- 在 Telegram/Discord 上跟进 agent 执行计划的进度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L40: `/plan` in core Hermes is a prompt, which the model can ignore. Plan Mode turns it into a lock. The lock covers the
> L46:  at Hermes' `pre_tool_call` hook, including file writes and patches, the terminal, code execution, sub-agents and
> L157: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-plan-mode 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 1414
    line [47, 48, 346, 344, 569, 652, 694, 742, 767, 773, 779, 786, 792, 1247, 1290, 1286, 1285, 1286, 1285, 1286, 1283, 1281]
```

2026-11-25 47 → 2026-12-24 1,281（+1,234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `5c04f4f9791f` · [字段定义](../../DATASET.md)*
