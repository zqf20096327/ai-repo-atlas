# mario-andreschak/FLUJO

⭐ 678 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**本地优先的可视化 AI agent 构建与自动化工作台**

FLUJO 是本地优先的开源 AI 工作区：将模型与应用（MCP）连接保存一次，以自然语言步骤列表或图形流程构建可复用 agent，支持分支、循环、子流与多模型编排；运行时逐步展示每个步骤与工具结果。同一配置可用于聊天、定时/事件触发的自动化和外部调用（OpenAI 兼容 /v1 与 MCP 传输端点）。桌面应用覆盖 Windows/macOS/Linux，也可通过 npx 或浏览器运行；工作区数据保存在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图形化 Agent Builder：分支、循环、子流与多专家协调
- MCP-native 应用接入，含工具检查器与本地 MCP 代理复用
- 自动化触发器：定时、文件变化、MCP 事件、网页变化、agent 链
- 多 agent 会议对话与带记忆、持续目标的 agent

## 适用场景

- 在不写代码的情况下可视化搭建多步骤 agent 工作流
- 对监控文件夹或 MCP 事件设置自动化任务
- 把已配置的流程作为工具暴露给 Cursor、Cline 等客户端调用
- 本地保存模型连接与工作区，跨聊天/自动化/外部应用复用

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: FLUJO is an open-source, local-first AI workspace. Save your model and app connections once, build reusable agents 
> L60: - **Choose your provider:** OpenAI, Azure OpenAI, Anthropic, Google Gemini, X.ai, OpenRouter, supported subscriptio
> L195: |`http://localhost:4200/v1`|Select a `flow-<your-flow-name>` model to run an agent through the OpenAI-compatible A

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 675 --> 680
    line [676, 677, 678, 677, 678, 679, 678, 677, 678, 678]
```

2026-11-28 676 → 2026-12-27 678（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f75f7e3cf495` · [字段定义](../../DATASET.md)*
