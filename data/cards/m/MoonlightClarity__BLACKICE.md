# MoonlightClarity/BLACKICE

⭐ 18 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/MoonlightClarity/BLACKICE) · [官网](https://moonlightclarity.github.io/BLACKICE/) · 个人维护

**Windows 桌面 AI agent：浏览器+文件+shell 工具与双向 MCP**

基于 Electron 与 Node.js 的 64 位 Windows 桌面 AI agent，为模型配备内置 Chromium 浏览器、本地文件访问、shell 命令执行、文档工具与持久聊天记录。支持跨轮次的自主 Goals（可设目标、完成标准、轮数上限与停止时间），并提供双向 MCP：可接入外部 MCP 服务器，也可把桌面工具暴露给 ChatGPT、Claude、Gemini 等 MCP 客户端。模型路由涵盖 Codex/Claude Code 账号、云 API、本地 llama.cpp/Ollama/LM Studio 与 Colab 远程 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人与 agent 共享同一浏览器会话，可带登录态交接标签页
- 双向 MCP：客户端接入外部服务器，服务端暴露桌面工具
- 自主 Goals 支持轮数上限、停止时间与 Windows 防睡眠
- Runtime 内可编辑技能、指令与工具描述并留存指令审计

## 适用场景

- 让 agent 在浏览器与文件系统上代为执行授权任务
- 把 Windows 桌面工具接入 ChatGPT/Claude 等 MCP 客户端
- 本地运行 llama.cpp/Ollama 模型驱动桌面自动化
- 夜间挂起长任务，靠 Goals 跨轮持续推进

## 场景标签

`AI 助手` `浏览器自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: BLACKICE is an open-source **AI desktop agent for 64-bit Windows** built with Electron and Node.js. It equips AI mo
> L23: - **Flexible model & GPU support:** Run **local LLMs** (bundled `llama.cpp`, Ollama, LM Studio), **remote Google Co

## 星数曲线

```mermaid
xychart-beta
    title "MoonlightClarity/BLACKICE 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25"]
    y-axis "stars" 10 --> 19
    line [11, 13, 18, 18]
```

2026-12-18 11 → 2026-12-25 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c1686f4deaee` · [字段定义](../../DATASET.md)*
