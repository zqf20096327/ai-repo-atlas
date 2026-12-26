# 100yenadmin/hermes-plan-mode

⭐ 1,278 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/100yenadmin/hermes-plan-mode) · 个人维护

**为 Hermes Agent 提供计划模式的插件：只读探索，批准后才能改文件**

Hermes Agent 的插件，将 /plan 提示升级为工具级锁：规划阶段只放行一组只读工具，在 pre_tool_call 钩子处拦截文件写入、终端、代码执行、子代理与 MCP 工具，直到用户通过批准卡放行。流程包括用 clarify 卡片提问、Markdown 计划文件、单次批准整份计划、同回合执行并用 todo 列表跟踪进度。适用于 CLI、TUI、Desktop 及 Telegram/Slack/Discord 等消息平台，无需 API key 或额外依赖，要求 Hermes ≥0.21.3。Codex app-server 运行时与 /background、btw 侧代理不受该锁约束。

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

- 在 pre_tool_call 钩子处只放行只读工具，文件写入与终端默认被拦截
- 整份计划一次批准；计划变更后需重新批准
- 同回合执行计划并在 todo 列表与进度卡中跟踪各步骤状态
- 覆盖 CLI/TUI/Desktop 及 Telegram、Slack、Discord 等消息平台的批准 UI

## 适用场景

- 让 agent 先给出只读探索出的计划，批准后再动代码
- 在 Telegram/Slack 等聊天平台远程审批 agent 的修改方案
- 限制 agent 在规划阶段误写文件或执行命令

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Plan mode for Hermes Agent: it explores read-only and writes a plan, and its edit tools stay blocked until you appro
> L40: `/plan` in core Hermes is a prompt, which the model can ignore. Plan Mode turns it into a lock. The lock covers the
> L43: It works on every interactive Hermes surface (CLI, TUI, Desktop and the messaging platforms) with no core changes.

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-plan-mode 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 1414
    line [47, 48, 346, 344, 569, 652, 694, 742, 767, 773, 779, 786, 792, 1247, 1290, 1286, 1285, 1286, 1285, 1286, 1283, 1281, 1279, 1278]
```

2026-11-27 47 → 2026-12-26 1,278（+1,231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f7eca0e40f4f` · [字段定义](../../DATASET.md)*
