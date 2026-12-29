# masonzhou848/agno-agents

⭐ 440 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/masonzhou848/agno-agents) · [官网](https://masonzhou848.github.io/agno-agents/) · 个人维护

**多 Agent 团队构建与运行框架，Windows 开发者 CLI**

面向在 Windows 10/11 桌面工作的自动化工程师，用于构建并运行协作式 AI agent 团队。核心机制包括团队编排（按 YAML 定义团队与 agent 归属工具）、工具与记忆管理、逐 agent 日志与 trace 视图调试、会话重放及 JSON 导出。提供 `agno init` 模板脚手架与 `agno run` 运行 CLI，支持单 agent 级重跑。README 以用户访谈形式呈现工作流，未给出详细安装命令或系统依赖清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `agno init` 模板脚手架生成团队配置、agent 定义与工具目录
- `agno run` 运行团队并输出逐 agent 日志与 trace 视图
- 会话重放与 JSON 运行历史导出
- 工具权限按 agent 显式声明与收紧的调试工作流

## 适用场景

- 用 agent 团队自动分类客服工单
- 对账与核对货运数据的多 agent 流程
- 在 Windows 桌面通过 CLI 运行和调试 agent 团队

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: Agno Agents - Multi-Agent Orchestration Framework on Windows 10/11
> L19: An automation engineer at a small logistics firm, using Agno Agents for about eight months to run teams of agents t
> L25: The day usually starts with `agno run` on a team definition I keep in a project folder, then watching the agent log

## 星数曲线

```mermaid
xychart-beta
    title "masonzhou848/agno-agents 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 15 --> 478
    line [53, 184, 269, 375, 440, 440]
```

2026-12-24 53 → 2026-12-29 440（+387）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a9dd5390bc00` · [字段定义](../../DATASET.md)*
