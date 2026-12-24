# Surething-io/cockpit

⭐ 50 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Surething-io/cockpit) · [官网](https://opencockpit.dev) · 组织维护 · 中文 README

**自托管开源 AI 编码驾驶舱，统一接入多种模型管理项目**

OpenCockpit 是一个开源、可自托管的 AI 编码驾驶舱，以 Web 服务形式在本地运行（npm 全局安装，默认端口 3457），通过标签页并排打开多个模型会话。每个标签页选择一个引擎（API key 或 coding-plan key 即用，无需逐家装 CLI），内置 Pi coding agent 可操作文件、Git、LSP、代码图谱、已登录的 Chrome 标签页（经浏览器扩展）与 PostgreSQL/MySQL/Redis/Neo4j 数据库；每次工具调用生成快照与 diff 供审查，7 天本地历史。支持子代理（Bots）、定时任务、手机 UI 与 Tailscale/LAN 远程访问。Windows 为实验性支持；默认引擎需安装 Claude Code。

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

- 9 种引擎原生接入：粘贴 API key 或 coding-plan key 即用，无需逐家安装 CLI
- agent 可操作已登录 Chrome、四种数据库与代码图谱（CodeGraph/Code Map）
- 每次工具调用（含 Bash）生成快照与 diff，含 7 天本地历史
- 桌面应用、手机 UI 与 Tailscale/LAN 远程访问，密钥留在本机

## 适用场景

- 在同一界面并排运行多个模型的编码会话并对比回答
- 让 agent 查数据库、操作浏览器并逐变更审查其改动
- 通过手机或远程网络接入本机的编码会话
- 用 /task、Bots 与定时任务把重复工作流固化

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: > **OpenCockpit is an open-source, self-hosted AI coding Cockpit.** Run any model — Claude, Codex, Grok Build, Gemi
> L40: **Claude** (default, official Agent SDK), **Codex**, **Grok Build**, **Antigravity** (Gemini, via Google's `agy` CL

## 星数曲线

```mermaid
xychart-beta
    title "Surething-io/cockpit 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-14", "2026-12-24"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-25 48 → 2026-12-24 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7473af7527d1` · [字段定义](../../DATASET.md)*
