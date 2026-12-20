# kekePower/cognito-ai-search

⭐ 284 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kekePower/cognito-ai-search) · [官网](https://blog.kekepower.com/blog/2025/may/30/new_release_-_cognito_ai_search_120.html) · 个人维护

**自托管的隐私优先 AI 搜索页：本地模型+SearXNG 生成答案**

自托管 Web 应用（默认 3000 端口），将本地 AI 助手与自建 SearXNG 元搜索结合：用户提问后由本地模型（经 Ollama 或 OpenAI 兼容服务器）生成回答，搜索结果来自自托管 SearXNG 实例。v1.4.0 支持多后端（Ollama、vLLM、LM Studio、Open WebUI、llama.cpp）、多轮追问、单条结果的深度分析、本地文档 RAG、可选记忆保存（mem0/webhook）与 PDF 报告导出。提供 Docker Hub 预构建镜像，详细配置见 HOWTO 文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 AI 与搜索，数据留在自有硬件上
- 多后端支持：Ollama 与 OpenAI 兼容服务器（vLLM、LM Studio、Open WebUI、llama.cpp）
- 多轮追问、单结果深度分析、零数据库本地文档 RAG
- 集成自托管 SearXNG 元搜索，聚合多引擎结果

## 适用场景

- 在自己设备上搭建不经过第三方的 AI 问答与网页搜索
- 需要搜索历史不被记录的匿名检索
- 配合本地文档做私有的检索增强问答

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: Cognito AI Search offers a secure and private way to find information and get answers. It's designed for individuals
> L10: - Multi-backend AI support for both Ollama and OpenAI-compatible servers (vLLM, LM Studio, Open WebUI, llama.cpp).
> L22: Imagine having an AI assistant that operates entirely on your own computer. Cognito AI Search makes this possible b

## 星数曲线

```mermaid
xychart-beta
    title "kekePower/cognito-ai-search 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 283 --> 285
    line [284, 284]
```

2026-11-21 284 → 2026-12-20 284（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `822c24676534` · [字段定义](../../DATASET.md)*
