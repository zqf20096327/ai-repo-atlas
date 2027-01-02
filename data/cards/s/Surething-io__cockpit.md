# Surething-io/cockpit

⭐ 50 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Surething-io/cockpit) · [官网](https://opencockpit.dev) · 组织维护

**自托管 AI 编码驾驶舱：多模型多标签并行的编程 Agent 工作台**

开源自托管的 AI 编码 Cockpit，以 npm 包与源码方式分发，支持每标签运行一个模型引擎（Claude/Codex/Grok/DeepSeek/GLM/Kimi/Ark/Bailian/Ollama）并排对比。内置 Pi 编码 Agent，可操作浏览器（Chrome 扩展）、数据库（PostgreSQL/MySQL/Redis/Neo4j）与代码图；每次工具调用生成快照，可按调用或按回合查看 diff。提供桌面应用（macOS/Windows）、手机 UI 与局域网/Tailscale 远程访问；无遥测、密钥留本地。默认引擎需安装 Claude Code。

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

- 每标签运行一个模型引擎，支持双窗格对比回答
- Agent 可驱动已登录 Chrome、PostgreSQL/MySQL/Redis/Neo4j 与 CodeGraph
- 每次工具调用（含 Bash）自动快照，7 天本地历史与逐行评论
- 桌面应用、手机 UI（/m）与带令牌认证的远程访问

## 适用场景

- 在自托管环境中并行运行多个模型的编码会话
- 让 AI Agent 操作浏览器与数据库并逐项审查改动
- 通过手机或局域网远程控制本机上的编码任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: > **OpenCockpit is an open-source, self-hosted AI coding Cockpit.** Run any model — Claude, Codex, Grok Build, Gemi
> L40: **Claude** (default, official Agent SDK), **Codex**, **Grok Build**, **Antigravity** (Gemini, via Google's `agy` CL
> L29: Claude Code and Codex now ship desktop apps with parallel sessions, terminals and diffs — built around one vendor's

## 星数曲线

```mermaid
xychart-beta
    title "Surething-io/cockpit 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2027-01-02"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-12-03 49 → 2027-01-02 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4f3645c5d860` · [字段定义](../../DATASET.md)*
