# AmineDjeghri/generative-ai-project-template

⭐ 119 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/AmineDjeghri/generative-ai-project-template) · [官网](http://aminedjeghri.com/generative-ai-project-template/) · 个人维护

**生成式 AI 项目脚手架：FastAPI+NiceGUI 聊天模板**

以模板仓库形式提供的生成式 AI 项目脚手架：内置 FastAPI 后端与 NiceGUI 前端的聊天应用，模型调用经 LiteLLM 路由到本地 Ollama 或云端 provider，通过 .env 配置 INFERENCE_*/EMBEDDINGS_* 切换。工程侧包含 uv workspace、just 任务脚本、Ruff、pre-commit 钩子、测试、Docker Compose、GitHub Actions 发布与 MkDocs 文档。使用前需安装 just、uv 等工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LiteLLM 统一接入本地 Ollama 与云端模型
- Docker Compose 提供 CPU 与 CUDA GPU 两种运行栈
- uv workspace + just 任务脚本 + pre-commit 钩子的工程化模板
- MkDocs 文档站与 GitHub Actions 发布流程内置

## 适用场景

- 从模板快速初始化一个聊天类生成式 AI 项目
- 本地 Ollama 与云端模型间切换开发环境
- 需要带测试、发布与文档流程的项目起点

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L18: A FastAPI backend and NiceGUI frontend for chat, with local Ollama
> L19: or cloud models through LiteLLM. Includes uv workspace tooling, tests,

## 星数曲线

```mermaid
xychart-beta
    title "AmineDjeghri/generative-ai-project-template 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-04", "2026-12-16", "2026-12-17"]
    y-axis "stars" 117 --> 121
    line [118, 120, 119, 119]
```

2026-11-18 118 → 2026-12-17 119（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `af83c37a46b7` · [字段定义](../../DATASET.md)*
