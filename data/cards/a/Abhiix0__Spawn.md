# Abhiix0/Spawn

⭐ 38 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Abhiix0/Spawn) · [官网](https://spawnio.pages.dev) · 个人维护

**Python 项目脚手架 CLI：创建、检查、诊断仓库并生成 agent 上下文**

本地运行的 Python 开发者 CLI，覆盖两条路径：通过 8 类模板（后端 API、CLI、自动化、AI 聊天机器人、AI Agent、RAG、数据项目、MCP Server）或粘贴任意目录结构来生成项目骨架，自动执行依赖安装、git init、uv 初始化；对已有仓库提供 inspect（只读结构摘要）、onboard（入口点与开发命令指南）、doctor（135 分健康评分与 --fix 自动修复）与 diagnose（Python 配置检查）。每个项目自带 AGENTS.md，非交互模式以命令行标志或 JSON 配置驱动。要求 Python 3.12+、uv 与 Git。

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

- 8 类模板 + 自定义目录结构粘贴生成，自动运行 uv add 安装依赖
- 每个项目生成 AGENTS.md，可选 --claude-md 生成 CLAUDE.md
- doctor 子命令给出 135 分制健康评分与优先修复建议，--fix 自动补齐缺失文件
- 非交互模式（--name/--template/--config JSON）适合脚本与 agent 调用

## 适用场景

- 快速初始化带测试、lint、CI 配置的 Python 项目骨架
- 接手陌生仓库时用 inspect/onboard 了解结构与入口
- 为 Claude 类编码 agent 准备带上下文文件的项目
- 用 doctor --fix 批量修复缺失的配置与文件

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Spawn is an open-source, local-first developer toolkit built to simplify how you start, understand, and work with so
> L39: |**Intent-based templates**|Backend API (FastAPI / Flask / Django), CLI Application (Typer / Click / Argparse), Aut
> L44: |**Non-interactive mode**|Scaffold with `--name`/`--template`/etc. flags or a `--config` JSON file — zero prompts, 

## 星数曲线

```mermaid
xychart-beta
    title "Abhiix0/Spawn 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-19"]
    y-axis "stars" 32 --> 39
    line [33, 36, 37, 38, 38]
```

2026-11-30 33 → 2026-12-19 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `5f0497ef2763` · [字段定义](../../DATASET.md)*
