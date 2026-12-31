# zzir/agents-go

⭐ 14 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zzir/agents-go) · 个人维护

**本地单二进制的 Agent 运行与调试工作台（Go）**

Go 编写的 agent 工作台与运行时：以单个二进制本地运行，无账号，使用用户自有的模型 API key。核心机制包括 Traces（查看模型调用、工具、handoff、guardrail 的时序与 token 用量）、Replay（编辑提示词后重放对比）、Fork/Regenerate、工具调用审批（Approvals）、Docker/E2B 沙箱执行，以及 MCP、Agent Skills、后台任务、Slack 集成。同一 runner 可通过 go get 作为 Go SDK 嵌入自研程序。API 为 pre-1.0，升级前建议固定版本并备份数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Traces 展示模型调用、工具、handoffs、guardrails 的时序、token 用量与错误
- Replay 编辑单个模型调用并与原结果对比，工具保持空闲
- Approvals 支持审核工具调用并按次或按会话授予信任
- 同一 runner 可作为 Go SDK 嵌入（go get github.com/zzir/agents-go）

## 适用场景

- 排查 agent 运行异常时查看模型实际所见并重放
- 本地搭建多 agent 会话工作台并接入自有模型 key
- 在 Go 程序中嵌入 agent 运行时
- 通过审批与沙箱机制控制 agent 的工具调用与命令执行

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L41: - **Traces** show model calls, tools, handoffs and guardrails with timing, token usage and errors.
> L57: Use the same runner in your Go program independently of the workbench.
> L63: One SDK version covers the runner, model providers, MCP, sandboxes, SQL

## 星数曲线

```mermaid
xychart-beta
    title "zzir/agents-go 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1ed7c5c02b6a` · [字段定义](../../DATASET.md)*
