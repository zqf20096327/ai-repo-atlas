# OJamals/fi

⭐ 15 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/OJamals/fi) · [官网](https://github.com/OJamals/fi) · 个人维护

**开发者用订阅账号驱动编码 agent 的跨平台桌面工作区**

开源编码应用（macOS/Windows/Linux，Electron），核心功能是在同一会话中切换多个 AI 订阅账号下的模型，并让 agent 在代码、桌面应用与浏览器中执行任务。机制包括 Cordis agent harness（按任务动态组装工具与技能指令）、本地项目记忆检索（限额注入摘录）、Agent Teams 与自动化任务、插件系统（可导入 Claude Code/Codex 插件目录）、原生 Computer Use 与 Chrome 连接器。安装提供安装包或 Node.js/pnpm 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一会话切换 Claude、ChatGPT、Grok、Copilot 等订阅模型
- 本地运行的项目记忆检索，摘录注入上限 909 UTF-8 字节
- 插件浏览/安装：Claude、Codex 与 fi 目录的技能、MCP server、hook
- 原生 Computer Use 与 Chrome 3.0 连接器，附基准数据

## 适用场景

- 在多个 AI 订阅之间复用同一编码会话切换模型
- 让 agent 跨桌面应用和 Chrome 标签页执行操作
- 跨会话复用项目决策记忆
- 导入并统一管理 Claude Code/Codex 插件

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: fi is an open-source coding app for macOS, Windows, and Linux. Switch models in the same chat and let agents work ac
> L36: The Cordis agent harness combines your enabled tools and skills in one Automatic preset for Desktop and Web. You ch
> L109: ## Supported providers

## 星数曲线

```mermaid
xychart-beta
    title "OJamals/fi 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 4 --> 16
    line [5, 10, 11, 14, 15, 15]
```

2026-11-15 5 → 2026-12-29 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e23ddc690c4d` · [字段定义](../../DATASET.md)*
