# Kohaku-Lab/KohakuTerrarium

⭐ 572 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Kohaku-Lab/KohakuTerrarium) · [官网](https://terrarium.kohaku-lab.org/) · 组织维护 · 中文 README

**构建、运行与组合 AI agent 的 Python 框架及应用**

定位为 agent 框架而非单一 agent 产品：将控制循环、工具分发、触发器、子代理、会话持久化等通用底座集中实现，用户通过配置与少量自定义模块生成新形态 agent。核心抽象为 creature（自带控制器/工具/触发器/子代理的独立 agent），由 Terrarium 图引擎托管多 agent 组合，Studio 层提供目录、身份与 web/桌面/API 管理面。提供 CLI/TUI/Web/桌面四种运行面、MCP 接入、包系统与市场、Python 库式嵌入。局限：README 明示不适合已被现有 agent 产品满足的稳定需求及亚 50ms 延迟场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六模块 creature 模型：新 agent 形态只需配置文件与少量自定义模块
- 内置会话持久化与恢复（kt resume）、可检索的历史记录（kt search）
- MCP 支持（stdio/streamable-HTTP），按 agent 或全局接入
- 多运行面：CLI、TUI、web 仪表盘、原生桌面应用

## 适用场景

- 快速定制一个带工具与子代理的专用 agent
- 在 Python 中以库形式嵌入 agent 做批处理或流水线
- 组装多 agent 团队并通过 web 仪表盘管理会话
- 用 Docker 或多节点 Lab 模式部署 agent 服务

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L51: KohakuTerrarium is a framework for building agents, not another agent.
> L57: The core abstraction is the **creature**: a standalone agent with its own controller, tools, sub-agents, triggers, 
> L159: Supports Codex OAuth, OpenRouter/OpenAI, native Anthropic, Google Gemini, Kimi Code, GLM Coding Plan, and any Open

## 星数曲线

```mermaid
xychart-beta
    title "Kohaku-Lab/KohakuTerrarium 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 555 --> 573
    line [556, 557, 558, 559, 560, 561, 562, 563, 565, 566, 567, 568, 572]
```

2026-11-27 556 → 2026-12-26 572（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d83dab686369` · [字段定义](../../DATASET.md)*
