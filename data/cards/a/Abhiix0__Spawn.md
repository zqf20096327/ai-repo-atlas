# Abhiix0/Spawn

⭐ 38 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Abhiix0/Spawn) · [官网](https://spawnio.pages.dev) · 个人维护

**面向开发者与 AI agent 的 Python 项目脚手架与仓库诊断 CLI**

本地运行的 Python 开发者 CLI：spawn create 按意图模板生成项目（Backend API、CLI、自动化、AI Chatbot、AI Agent、RAG、数据项目、MCP Server 共 8 类），支持粘贴自定义目录结构、自动 git init 与 uv 依赖安装；spawn doctor 体检打分并可 --fix，inspect/onboard/diagnose 以只读方式分析现有仓库的语言、依赖、入口点与配置。每个生成项目附带 AGENTS.md，支持 --config JSON 的非交互模式，面向开发者、脚本与 AI coding agents。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 类意图模板生成项目，含 AI Chatbot/Agent/RAG/MCP Server
- 粘贴 Tree/Markdown/缩进三种文本格式即按结构生成
- doctor 体检 135 分制并自动修复缺失文件与配置
- inspect/onboard 只读输出仓库语言、依赖与入口点分析

## 适用场景

- 初始化带 ruff/pytest/CI 配置的 Python 项目
- 接手陌生仓库时快速了解结构与开发命令
- 为 AI agent 生成带 AGENTS.md 的项目底座

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Spawn is an open-source, local-first developer toolkit built to simplify how you start, understand, and work with so
> L39: |**Intent-based templates**|Backend API (FastAPI / Flask / Django), CLI Application (Typer / Click / Argparse), Aut
> L45: |**Agent context files**|Every project ships an `AGENTS.md`; add `--claude-md` for an identical `CLAUDE.md` alongsi

## 星数曲线

```mermaid
xychart-beta
    title "Abhiix0/Spawn 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-22"]
    y-axis "stars" 32 --> 39
    line [33, 36, 37, 38, 38]
```

2026-11-30 33 → 2026-12-22 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `08334b88fdad` · [字段定义](../../DATASET.md)*
