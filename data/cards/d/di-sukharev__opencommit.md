# di-sukharev/opencommit

⭐ 7,560 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/di-sukharev/opencommit) · [官网](https://www.npmjs.com/package/opencommit) · 个人维护

**面向开发者的 Git 提交信息生成 CLI 工具**

以 CLI 命令 `oco` 运行的工具，读取暂存的改动并调用 LLM 生成提交信息。支持多 provider 配置（OpenAI、Anthropic、Azure、Gemini、Groq、Mistral、DeepSeek、OpenRouter 等），并可通过 Ollama 或 llama.cpp 使用本地模型。提供 GitMoji、提交说明、多语言、代理、自定义 prompt 模块（@commitlint）等配置项，API key 存于本地配置文件。需 npm 全局安装并配置 API key 或本地推理端点。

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

- 一条命令为暂存改动生成提交信息
- 支持 10+ LLM provider 及 OpenAI 兼容网关自定义 URL
- 支持 Ollama/llama.cpp 本地模型推理
- GitMoji、多语言 locale、@commitlint prompt 模块可配置

## 适用场景

- 日常开发中快速生成规范的 conventional commit 信息
- 断网或隐私敏感环境下用本地 Ollama/llama.cpp 模型生成提交信息
- 团队统一提交信息风格并支持多语言描述

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L14: ## Setup OpenCommit as a CLI tool
> L166: OCO_AI_PROVIDER=<openai (default), anthropic, azure, ollama, llamacpp, mlx, gemini, flowise, groq, mistral, deepse

## 星数曲线

```mermaid
xychart-beta
    title "di-sukharev/opencommit 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 7552 --> 7561
    line [7557, 7555, 7554, 7553, 7556, 7557, 7558, 7557, 7558, 7557, 7558, 7557, 7556, 7557, 7555, 7556, 7557, 7560]
```

2026-12-01 7,557 → 2026-12-30 7,560（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `64bc744a14fa` · [字段定义](../../DATASET.md)*
