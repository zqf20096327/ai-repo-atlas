# YunTaiHua/illusion-agent

⭐ 96 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/YunTaiHua/illusion-agent) · [官网](https://github.com/YunTaiHua/illusion-agent/releases) · 个人维护 · 中文 README

**开源多模型 AI agent 平台：终端+浏览器统一入口，跨平台运行**

将多 provider LLM 网关、中英双语 CLI、浏览器 Web UI 与插件生态整合为单一 agent 平台，支持 Windows/macOS/Linux。内置工具集、子 agent、两种上下文压缩方式、MCP server、hooks、cron 定时任务及飞书/微信/QQ 消息通道；附带 Agent 可驱动的内置浏览器。提供 PyPI 安装与内置 Python/Node.js 运行时的 Electron 桌面安装包（Windows/macOS/Linux）。架构上复用 Claude Code 提示词、kimi-cli 基础设施等多个开源项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 支持：Anthropic、OpenAI、Copilot、Codex 及任意兼容端点
- 内置 Agent 可驱动浏览器（ARIA 快照、ref 交互、元素选取）
- 插件、hooks、skills、MCP server 组成的扩展系统
- Electron 桌面版捆绑 Python 3.12 与 Node.js 24，免环境配置

## 适用场景

- 在终端或浏览器中运行接入多家模型的 agent
- 通过 cron 调度器与消息通道做无人值守自动化
- 在 Windows 环境下使用深度优化的 CLI agent

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: IllusionAgent is an open-source AI agent platform. It unifies a multi-provider
> L18: sub-agents, two compaction methods, MCP server support, hooks, plugins, and
> L34: - 🔌 **Flexible Extension System** - Plugins, hooks, skills, MCP servers

## 星数曲线

```mermaid
xychart-beta
    title "YunTaiHua/illusion-agent 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 83 --> 97
    line [84, 85, 86, 87, 88, 89, 90, 93, 94, 95, 96, 96]
```

2026-11-25 84 → 2026-12-24 96（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `eca95d8790ff` · [字段定义](../../DATASET.md)*
