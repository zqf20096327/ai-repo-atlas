# Kohaku-Lab/KohakuTerrarium

⭐ 572 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Kohaku-Lab/KohakuTerrarium) · [官网](https://terrarium.kohaku-lab.org/) · 组织维护 · 中文 README

**构建与组合多智能体的 Python agent 框架，自带运行时与界面**

定位为构建 agent 的框架而非单个 agent 产品：将控制循环、工具分发、触发器、子 agent、会话持久化、多 agent 连线等共性底座集中实现。核心抽象是 creature（独立 agent），由 Terrarium 图引擎托管，上层 Studio 管理目录、会话与 Web/桌面/API 界面。提供 Python 库 API（Agent.build、类型化 TurnResult、组合运算符）、CLI/TUI/Web/桌面多种运行面、包系统与市场（kt install），以及 MCP 接入。要求 Python 3.12+；提供一键安装脚本与 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六模块 creature 模型（controller/tools/triggers/sub-agents 等）作为一等抽象
- 会话持久化、恢复与可搜索历史（kt resume / kt search）
- MCP 支持：stdio / streamable-HTTP 服务器按 agent 或全局接入
- CLI、TUI、Web dashboard 与原生桌面应用多种运行面

## 适用场景

- 需要自定义 agent 形态而不想重写运行时底座
- 用 Python 把 agent 嵌入批处理任务、机器人或流水线
- 组合多个 agent 成团队并跨机器部署

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L51: KohakuTerrarium is a framework for building agents, not another agent.
> L55: KohakuTerrarium puts that substrate in one place, so the next agent shape costs a config file and a few custom modu
> L57: The core abstraction is the **creature**: a standalone agent with its own controller, tools, sub-agents, triggers, 

## 星数曲线

```mermaid
xychart-beta
    title "Kohaku-Lab/KohakuTerrarium 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 555 --> 573
    line [556, 557, 558, 559, 560, 561, 562, 563, 565, 566, 567, 568, 572, 572]
```

2026-11-28 556 → 2026-12-27 572（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e5677c64f66f` · [字段定义](../../DATASET.md)*
