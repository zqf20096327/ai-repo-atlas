# Surething-io/cockpit

⭐ 50 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Surething-io/cockpit) · [官网](https://opencockpit.dev) · 组织维护 · 中文 README

**自托管的 AI 编程驾驶舱：多模型并驱、全程可审查**

OpenCockpit 是一个开源、自托管的 AI 编程 Cockpit，基于 Claude Agent SDK 与内嵌 Pi coding agent 构建。同一界面以多标签并排运行 Claude、Codex、Grok Build、DeepSeek、GLM、Kimi、Ark、百炼及本地 Ollama 等 9 种引擎，agent 可操作已登录的 Chrome 浏览器（经 Bridge 扩展）、PostgreSQL/MySQL/Redis/Neo4j 数据库与代码图（CodeGraph），每次工具调用（含 Bash）生成本地快照与 diff。提供桌面应用（macOS/Windows）、手机 UI 与局域网/Tailscale 远程访问；无遥测，密钥留在本机。要求 Node.js ≥22.19、Git，默认引擎依赖 Claude Code CLI；Windows 支持为实验性。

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

- 多模型原生接入：API key 或 coding-plan key 即用，无需逐家装 CLI
- 每次工具调用（含 Bash）本地快照，支持逐调用/逐轮 diff 与行内评论回传
- agent 可驱动已登录 Chrome 标签页与 PostgreSQL/MySQL/Redis/Neo4j
- CodeGraph 与 Code Map 呈现调用关系、变更影响与共编历史

## 适用场景

- 在同一界面并排对比不同模型对同一任务的回答
- 让 agent 修改代码时逐步审查每个变更快照
- 通过手机或远程网络访问本机的编程会话
- 用 /bot 子代理与定时任务编排多会话工作流

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: > **OpenCockpit is an open-source, self-hosted AI coding Cockpit.** Run any model — Claude, Codex, Grok Build, Deep
> L31: - **any model runs natively** — paste an API key or a coding-plan key; no vendor CLI to install per model;
> L128: Next.js 16 · React 19 · TypeScript · TailwindCSS · xterm.js · node-pty · Shiki · tree-sitter (WASM) · i18next · Cl

## 星数曲线

```mermaid
xychart-beta
    title "Surething-io/cockpit 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-14", "2026-12-19"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-20 48 → 2026-12-19 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0ce2943c6e01` · [字段定义](../../DATASET.md)*
