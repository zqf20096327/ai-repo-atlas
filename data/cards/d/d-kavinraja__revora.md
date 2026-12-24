# d-kavinraja/revora

⭐ 140 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/d-kavinraja/revora) · [官网](https://revora-pr.vercel.app/) · 个人维护

**自托管的 PR AI 代码审查平台：整仓索引后生成并核验评审意见**

Revora 是 MIT 许可的开源自托管代码审查平台，面向需要 GitHub PR 自动评审的开发者/团队。核心机制：每次 PR 时克隆仓库，构建含 8 种代码图（import/call/module/file/API/config/DB/test）与 17 种仓库智能检测器的索引，检索 diff 相关文件并按 token 预算压缩成提示词，再调用用户自配的 LLM 生成发现；验证引擎对模型输出逐条对照代码复核，去幻觉、去重、按严重度排序后才发布到 PR。支持 BYOK 多提供商路由、本地 kLLM 推理、AI 聊天工作区与管理控制台。Docker Compose 或 no-Docker 启动器两种运行方式，默认本地 SQLite 存储。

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

- 整仓索引：8 种代码图 + 17 类仓库智能分析，检索 diff 相关上下文
- 验证引擎复核 AI 发现，去幻觉、去重、按严重度排序后发布
- BYOK 多提供商：Gemini/OpenAI/Claude/DeepSeek/Groq/NVIDIA NIM/OpenRouter/Cohere/Mistral/xAI/Ollama 经 LiteLLM 路由，支持 OpenAI 兼容自定义 base_url
- kLLM 本地推理为默认路径，kLLM Cloud 为可选中继

## 适用场景

- 给自己的 GitHub 仓库配置自动化 PR 代码审查
- 本地模式下审查本地 checkout 的代码而不接入 GitHub
- 自托管并保留全部数据，使用自己的 API key 与模型配置

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  Self-hosted AI code review that indexes your whole repo before commenting on your PR.
> L36: Revora is **self-hosted** and **bring-your-own-key**: you run the stack (Docker Compose or the
> L65: - **Bring your own key** across Gemini, OpenAI, Claude, DeepSeek, Groq, NVIDIA NIM, OpenRouter, Cohere, Mistral, xA

## 星数曲线

```mermaid
xychart-beta
    title "d-kavinraja/revora 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 155
    line [10, 13, 14, 15, 35, 73, 86, 95, 109, 116, 126, 131, 135, 137, 142, 141, 139, 137, 139, 140]
```

2026-11-25 10 → 2026-12-24 140（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6c617f41edc7` · [字段定义](../../DATASET.md)*
