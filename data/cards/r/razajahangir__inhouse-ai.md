# razajahangir/inhouse-ai

⭐ 47 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/razajahangir/inhouse-ai) · [官网](https://inhouse-ai.razajahangir.dev) · 个人维护

**私有硬件上的文档问答自托管问答栈**

单文件 Docker Compose 部署的自托管私有 AI 栈，组件包括 Open WebUI（多用户聊天与内置 RAG）、LiteLLM（网关，记录模型/耗时/tokens）、Ollama 或 vLLM（本地模型服务）、Postgres+pgvector（用户、聊天与向量存储）。通过 Tailscale 或 Cloudflare Tunnel 提供远程访问，无入站端口；每个用户文档相互隔离，回答附带引用。安装脚本询问访问方式与模型服务器选择后启动栈。MIT 许可，各组件保留自身许可。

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

- 单 Docker Compose 文件编排 Open WebUI、LiteLLM、Ollama/vLLM、Postgres+pgvector
- 本地推理与本地存储，提示词与文件不出本机
- LiteLLM 网关可从小机 Ollama 换到 GPU 服务器 vLLM，仅改一行配置
- 逐用户隔离的知识库与附带引用的回答

## 适用场景

- 在自己硬件上运行私有文档问答助手
- 团队内部多用户共享本地模型与知识库
- 从 CPU 笔记本起步，后续迁移到 GPU 服务器

## 场景标签

`文档问答` `RAG` `模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Browser to Tailscale, Cloudflare Tunnel or this machine only, then Open WebUI, LiteLLM, Ollama or vLLM, with Postg
> L22: One Docker Compose file, built on established open-source projects. No AI provider ever sees
> L48:  Open WebUI talks to LiteLLM, which routes to Ollama on small machines or vLLM on GPU servers.

## 星数曲线

```mermaid
xychart-beta
    title "razajahangir/inhouse-ai 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 51
    line [3, 12, 44, 47, 47]
```

2026-12-13 3 → 2026-12-18 47（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f378c0a142f8` · [字段定义](../../DATASET.md)*
