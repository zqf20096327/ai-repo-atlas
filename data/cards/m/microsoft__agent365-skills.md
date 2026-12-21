# microsoft/agent365-skills

⭐ 60 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/microsoft/agent365-skills) · 组织维护

**为 Agent 365 接入 AI Teammate 的 Claude Code/Copilot 技能包**

微软发布的 AI coding skills 与 MCP 配置集合，覆盖 Agent 365 全生命周期：将 agent 转为 AI Teammate、注册 Blueprint、接入 WorkIQ MCP 服务器、配置 OTel 可观测性、校验 A365 遥测代码、本地测试。含 a365-setup 入口技能，可检测 agent 技术栈并分发到 8 个子技能，并通过本地 .local.json 缓存检测结果以减少 LLM 轮次消耗。以 Claude Code plugin、gh skill、.agents/skills 目录三种方式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个技能覆盖 A365 注册、托管、可观测性、WorkIQ 工具接入
- a365-setup 自动检测 agent 技术栈并按能力矩阵分发子技能
- 本地检测缓存文件减少重复工具调用与用户往返
- 支持 .NET、Node.js、Python 三种 agent 栈

## 适用场景

- 把已有 agent 发布为具备 M365 身份的 AI Teammate
- 为 agent 接入 WorkIQ MCP 工具与 Teams 托管层
- 为 A365 agent 配置可观测性与遥测校验
- 在本地用 AgentsPlayground 测试 agent

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: Agent skills and MCP configuration for Microsoft Agent 365 — works with Claude Code and GitHub Copilot. Skills cover
> L14: - **a365 CLI** — `dotnet tool install -g Microsoft.Agents.A365.DevTools.Cli`
> L146: ### `a365-setup` — A365 Onboarding Entry Point

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/agent365-skills 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-21"]
    y-axis "stars" 55 --> 61
    line [56, 57, 58, 59, 60, 60]
```

2026-11-22 56 → 2026-12-21 60（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cfc4df9b59a7` · [字段定义](../../DATASET.md)*
