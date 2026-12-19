# Codara-Solutions/codara-studio

⭐ 96 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Codara-Solutions/codara-studio) · [官网](https://studio.codarasolutions.com) · 组织维护

**AI 编程 Agent 的桌面统一管控台：终端、编排与预览**

面向已在终端使用编程 Agent 的开发者，把终端、多个 Agent CLI（Claude Code、Codex、Grok、Pi）、内置 Chromium 浏览器和编排 Agent Cora 集中到一个窗口。通过 shell 集成检测命令与 Agent 回合的开始/结束，MCP 工具驱动浏览器，自动化模块按计划或 git 事件运行 Agent 工作流，支持每个 CLI 多账号切换。macOS/Windows 提供安装包，Linux 需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude Code、Codex、Grok、Pi 等 Agent CLI 一键分屏运行
- Cora 编排 Agent：规划任务、分发给多个 worker 并检查结果
- Agent 可通过 MCP 工具驱动的内置 Chromium 浏览器
- 基于 Agent worker 的自动化图，支持计划、git 事件与预算限制

## 适用场景

- 在多个项目里并行运行多个终端编程 Agent
- 把大任务交给 Cora 分发并监管多个 Agent worker
- 为 Agent 提供可操作的浏览器环境做验证

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Codara Studio is a desktop app for working with AI coding agents. It puts
> L9: It is for developers who already use terminal coding agents and want one
> L64: To connect to your agents, Codara passes its MCP server and hooks on the

## 星数曲线

```mermaid
xychart-beta
    title "Codara-Solutions/codara-studio 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 69 --> 99
    line [71, 84, 97, 96]
```

2026-12-16 71 → 2026-12-19 96（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `0ca78d5c516c` · [字段定义](../../DATASET.md)*
