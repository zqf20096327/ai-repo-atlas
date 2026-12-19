# 99apps-id/termigo

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/99apps-id/termigo) · 组织维护

**终端优先的 AI 原生开发环境：终端/编辑器/SSH/Agent 一体**

基于 Tauri 2 + Rust、React 19 前端的开源开发环境，将原生 PTY 终端（多标签、分屏、tmux 持久化）、代码编辑器、文件浏览器、git 图与 Web 预览集成于一窗口，并带一个可用自有 API key 或本地模型运行的 Agent 侧栏。Agent 支持约 125 个工具、按需加载以降低 token 消耗，提供技能文件（SKILL.md）、项目/全局记忆、并行子 Agent（默认并发 4、嵌套上限 3）、审批队列、运行日志与中断恢复。另附 Go 编写的 CLI 伙伴 termi-go 用于自动化 agent 运行、MCP 与项目脚手架。无遥测、无账号要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 多供应商接入与本地模型（LM Studio、MLX、Ollama）
- 技能与记忆机制：SKILL.md 程序沉淀与 .termigo/memory.md 事实记录
- 并行子 Agent 与审批队列，所有变更操作需用户确认
- 上下文超限时压缩转录并自动恢复同一运行

## 适用场景

- 在一个窗口内完成终端、编辑、git 与 SSH 远程开发
- 用自己的 API key 或本地模型运行编码 Agent
- 让 Agent 记录项目约定与调试路径供后续会话复用
- 通过 termi-go CLI 自动化 Agent 任务与项目脚手架

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: **Termigo** is a lightweight open-source, terminal-first AI-native development
> L65: ### AI agent
> L67: - **BYOK providers:** OpenAI, Anthropic (Claude), Google (Gemini), Groq,

## 星数曲线

```mermaid
xychart-beta
    title "99apps-id/termigo 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-20 25 → 2026-12-19 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ddb5a13c4af7` · [字段定义](../../DATASET.md)*
