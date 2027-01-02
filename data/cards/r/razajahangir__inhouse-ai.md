# razajahangir/inhouse-ai

⭐ 52 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/razajahangir/inhouse-ai) · [官网](https://inhouse-ai.razajahangir.dev) · 个人维护

**自托管私有 ChatGPT 式文档问答助手，一键 Docker 部署**

将 Open WebUI、LiteLLM、Ollama 或 vLLM 与 Postgres（pgvector）编排为一个 Docker Compose 私有网络栈，在自有硬件上运行多用户聊天、本地语言模型与带引用的文档问答（RAG）。提供一行安装脚本，交互选择访问方式（Tailscale、Cloudflare Tunnel 或仅本机）与模型服务器；首位注册用户成为管理员。推理、嵌入、存储全部留在本地，各组件保持自身许可。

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

- 一个 Docker Compose 文件编排 Open WebUI + LiteLLM + Ollama/vLLM + Postgres/pgvector
- 带引用的私有文档问答，用户文档相互隔离
- LiteLLM 网关按硬件路由：CPU 小机器走 Ollama，GPU 服务器走 vLLM，切换仅改一行
- 记录每次调用的模型、tokens 与耗时到自有 Postgres

## 适用场景

- 在内网/自有服务器搭建多用户私有 AI 问答助手
- 对内部文档做带出处的检索问答
- 从 CPU 笔记本起步、后续迁移到 GPU 服务器的自托管部署

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L10:  Private AI for your documents. Runs on your hardware. Nothing leaves it.
> L21: Multi-user chat, local language models, and answers from your own documents, with citations.
> L58: |**Open WebUI**|Chat, users, knowledge bases, built-in RAG|

## 星数曲线

```mermaid
xychart-beta
    title "razajahangir/inhouse-ai 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 56
    line [3, 12, 44, 47, 49, 50, 51, 52, 52]
```

2026-12-13 3 → 2027-01-02 52（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4bcf55198139` · [字段定义](../../DATASET.md)*
