# 100yenadmin/hermes-plan-mode

⭐ 1,460 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/100yenadmin/hermes-plan-mode) · 个人维护

**为 Hermes Agent 提供计划模式插件：只读探索、审批后才解锁编辑**

一个 Hermes Agent 插件：输入 /plan 后，代理仅能使用只读工具探索代码，将计划写为 Markdown 文件并通过审批卡片提交；在用户批准前，文件写入、终端、代码执行、子代理与 MCP 工具均在 pre_tool_call 钩子处被拦截。批准后代理在同一回合实施计划并用 todo 列表跟踪进度。提供 /planmode status/list/resume/off 等命令，支持 CLI、TUI、Desktop 及 Telegram、Slack、Discord 等消息平台，无 API key 与额外依赖。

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

- 通过 pre_tool_call 钩子拦截写入类工具，计划批准前保持只读
- 审批卡片支持自动接受编辑、逐文件审查或继续规划三种选择
- 计划文件写入 <cwd>/.hermes/plans，变更后需重新审批
- 同一张审批/进度卡片覆盖 CLI、TUI、Desktop 与多个消息平台

## 适用场景

- 让代理先出计划、经我批准后再动手改代码
- 在 Telegram/Slack 上审批代理的编码计划
- 逐文件审查代理的每一次写入与补丁

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Plan mode for Hermes Agent: it explores read-only and writes a plan, and its edit tools stay blocked until you appro
> L21: No API keys and no extra dependencies. It needs Hermes 0.21.3 or newer on the classic CLI, and 0.21.5 (v2026.9.24) 
> L46:  at Hermes' `pre_tool_call` hook, including file writes and patches, the terminal, code execution, sub-agents and

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-plan-mode 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 233 --> 1573
    line [346, 344, 569, 652, 694, 742, 767, 773, 779, 786, 792, 1247, 1290, 1286, 1285, 1286, 1285, 1286, 1283, 1281, 1279, 1278, 1379, 1460, 1461, 1462, 1462]
```

2026-12-03 346 → 2027-01-02 1,462（+1,116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c244f943c4d2` · [字段定义](../../DATASET.md)*
