# Surething-io/cockpit

⭐ 50 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Surething-io/cockpit) · [官网](https://opencockpit.dev) · 组织维护 · 中文 README

**自托管 AI 编码驾驶舱：一界面运行多模型并审查 agent 改动**

基于 Claude Agent SDK 与 Pi coding agent 的自托管 Web 工作台，通过 npm 全局安装后在本地启动服务。每个标签页接入一个模型引擎（Claude、Codex、Grok Build、Antigravity、DeepSeek、GLM、Kimi、Ark、Bailian、本地 Ollama），agent 可操作登录态 Chrome、PostgreSQL/MySQL/Redis/Neo4j 及代码图（CodeGraph/Code Map）。每次工具调用生成快照与 diff，提供 /cr、/ar 等审查命令与自定义 SKILL.md 技能；支持桌面应用、手机 UI 与 Tailscale/LAN 远程访问，本地运行无遥测。Windows 为实验性支持。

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

- 每标签页一个引擎，支持 9 类模型，API key 或 coding-plan key 即接入，Ollama 无需配置
- agent 驱动登录态 Chrome 标签、PostgreSQL/MySQL/Redis/Neo4j 与代码图
- 每次工具调用（含 Bash）快照，7 天本地历史，逐调用或逐轮 diff 审查
- 桌面端（macOS/Windows）、手机 UI、LAN/Tailscale 远程访问与 token 认证

## 适用场景

- 在本地托管一个界面并行运行多家模型做编码会话
- 让 agent 操作浏览器与数据库后逐条审查其改动
- 内网/手机远程访问自己机器上的编码 agent

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: > **OpenCockpit is an open-source, self-hosted AI coding Cockpit.** Run any model — Claude, Codex, Grok Build, Gemi
> L40: **Claude** (default, official Agent SDK), **Codex**, **Grok Build**, **Antigravity** (Gemini, via Google's `agy` CL
> L92: **Requirements:** macOS, Linux or Windows (experimental) · Node.js ≥ 22.19 · Git · Claude Code for the default engi

## 星数曲线

```mermaid
xychart-beta
    title "Surething-io/cockpit 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-14", "2026-12-22"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-23 48 → 2026-12-22 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3a4452d5f752` · [字段定义](../../DATASET.md)*
