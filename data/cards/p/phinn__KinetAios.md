# phinn/KinetAios

⭐ 18 · TypeScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/phinn/KinetAios) · [官网](https://phinn.github.io/KinetAios/) · 个人维护 · 中文 README

**本地优先的多引擎 AI Agent 桌面面板，一个窗口运行七个引擎**

基于 Electron 的本地优先 AI Agent 桌面面板，支持 Windows 11 与 macOS。单窗口并行运行七个引擎：自研 Direct V1–V5 ReAct 系列加 Claude Code 与 Codex 进程，可按会话切换、跨引擎 Pipeline 交接上下文。提供 30+ 内置工具、MCP 客户端与服务器、Skills/插件自动扫描加载、SQLite 长期记忆与记忆图谱、全局快捷键面板、Computer Use 操作。无需账号与中继服务器，仅使用用户自己的 LLM API key（默认预设 GLM/智谱）。提供安装包与源码构建两种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个引擎一窗口并行：Direct V1–V5 + Claude Code + Codex，按会话切换
- 本地 SQLite 长期记忆自动抽取事实，跨引擎跨会话共享
- 内置 MCP 客户端+服务器，远程机器可经 run_agent 调用本地 Agent
- 30+ 内置工具含 Computer Use（截图/鼠标/键盘，零外部依赖）

## 适用场景

- 在同一窗口并行管理多个项目的 Agent 会话并追踪 token 成本
- 让多个引擎共享同一份长期记忆与项目规则
- 通过 MCP Server 从远程机器控制本地 Agent 执行任务
- 用全局快捷键从任意位置唤起 Agent 快捷面板

## 场景标签

`Agent 框架` `Agent 记忆` `编码 Agent` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L22: A **local-first AI agent dashboard** for **Windows 11 and macOS — both first-class platforms** (the "Win" folder na
> L26: - 🔀 **Seven engines, one window** — Direct V1–V5 (in-house ReAct line) + Claude Code + Codex; switch per session, h

## 星数曲线

```mermaid
xychart-beta
    title "phinn/KinetAios 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-23", "2026-12-27"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-28 16 → 2026-12-27 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0f8d3bbe7362` · [字段定义](../../DATASET.md)*
