# Abhiix0/Spawn

⭐ 37 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Abhiix0/Spawn) · [官网](https://spawnio.pages.dev) · 个人维护

**给开发者与 AI agent 的 Python 项目脚手架与仓库诊断 CLI**

本地运行的 Python CLI：spawn create 通过意图模板（后端 API、CLI 应用、自动化工具、AI 聊天机器人、AI Agent、RAG、数据项目、MCP Server）或粘贴任意目录结构生成项目，自动执行 uv add 安装依赖、git/uv 初始化并生成 AGENTS.md 上下文文件；spawn doctor 打分并自动修复缺失配置，inspect/onboard/diagnose 对现有仓库做只读的结构、入口与 Python 环境检查。支持 --name/--template/--config JSON 的非交互模式供脚本与 agent 调用。要求 Python 3.12+、uv 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 类意图模板 + 粘贴目录结构自定义生成项目
- 生成项目自带 AGENTS.md，可选生成 CLAUDE.md
- spawn doctor 健康打分、--fix 自动补齐缺失文件与配置（不覆盖、不装包）
- inspect/onboard/diagnose 只读分析现有仓库的语言、依赖与入口

## 适用场景

- 几分钟内按模板初始化一个带 ruff/pytest/GitHub Actions 的 Python 项目
- 接手陌生仓库时快速了解结构、入口点和开发命令
- 让 AI coding agent 用非交互模式安全地创建与检查项目

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Spawn is an open-source, local-first developer toolkit built to simplify how you start, understand, and work with so
> L39: |**Intent-based templates**|Backend API (FastAPI / Flask / Django), CLI Application (Typer / Click / Argparse), Aut
> L44: |**Non-interactive mode**|Scaffold with `--name`/`--template`/etc. flags or a `--config` JSON file — zero prompts, 
> L48: |**spawn doctor**|Scores your project's health out of 100, with per-category breakdowns and a prioritized next step

## 星数曲线

```mermaid
xychart-beta
    title "Abhiix0/Spawn 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 32 --> 38
    line [33, 36, 37, 37]
```

2026-11-30 33 → 2026-12-06 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `78749f2ac027` · [字段定义](../../DATASET.md)*
