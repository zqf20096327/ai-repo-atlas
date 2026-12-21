# reid41/QA-Pilot

⭐ 327 · Svelte · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/reid41/QA-Pilot) · 个人维护 · 中文 README

**面向开发者的 GitHub 代码仓库 LLM 问答与导航工具**

交互式聊天项目：通过 git clone 或本地目录上传将 GitHub 公共仓库索引后，用在线/本地 LLM 进行快速理解与导航问答。支持多会话与聊天历史存储、会话搜索，集成 codegraph 查看 Python/Go 文件结构，检索可用 FlashRank 重排（rr: 前缀）。后端 FastAPI + LangChain，前端 Svelte，会话数据存 PostgreSQL，向量库为 chromadb。作者声明这是验证全本地方案的测试项目，不用于生产环境，多个文件数量与体积上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多提供商接入：ollama、openai、anthropic、zhipuai、nvidia、tongyi、moonshot、localai、llamacpp、llmman 等
- 本地目录上传快照索引（无需 git clone），支持 .py/.md/.js/.go 等文本格式
- codegraph 可视化 Python/Go 代码，rr:/rsd: 检索命令与 FlashRank 重排
- FastAPI + Svelte 架构，聊天历史存 PostgreSQL

## 适用场景

- 向 LLM 提问以快速理解一个 GitHub 代码仓库
- 上传本地源码目录后进行问答与代码导航
- 用本地模型（ollama/llamacpp/localai）搭建私有化代码问答环境

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: QA-Pilot is an interactive chat project that leverages online/local LLM for rapid understanding and navigation of Gi
> L31: * Support the different LLM models
> L68: * This is a test project to validate the feasibility of a fully local solution for question answering using LLMs an

## 星数曲线

```mermaid
xychart-beta
    title "reid41/QA-Pilot 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 326 --> 329
    line [328, 327, 327]
```

2026-11-22 328 → 2026-12-21 327（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e7590ed14189` · [字段定义](../../DATASET.md)*
