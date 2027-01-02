# kmkarakaya/ragstation

⭐ 57 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管多租户 RAG 服务器：文档索引、检索与有据回答**

LLM 无关的本地优先检索服务：上传或读取文件夹中的多格式文档（含 OCR 扫描件），按集合索引，提供带出处的段落检索、元数据过滤、可选重排与混合检索；可接任意 OpenAI 兼容聊天 API 生成有据回答（可选）。面向团队、开发者与个人，支持 MCP 接入 AI 助手、REST API、Web 管理面板、用户角色与审计日志。以 Docker Compose 单命令运行，默认内嵌 Chroma 向量库，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多集合管理，每集合独立索引、嵌入模型与设置
- 内置 EmbeddingGemma 在 CPU 上运行，无需配置
- 混合检索、重排、MMR 多样性与检索评估 API
- MCP 协议接入 AI 助手，REST API 与聊天小部件

## 适用场景

- 团队在自己的服务器上对手册与政策文档做问答
- 为聊天机器人或客服小部件提供检索后端
- 个人在本地电脑检索自己的文档库
- 把文档接入 AI 助手或 agent

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L1: RAGStation: a self-hosted, LLM-agnostic RAG server with easy multi-collection management and a web admin panel
> L5: An LLM-agnostic retrieval server that finds the evidence in your documents. Run it on your own computer or server an
> L54: - **Search from AI assistants (MCP).** Assistants that speak the Model Context Protocol search a collection with it
> L71: - **One command to run.** `docker compose up -d` starts RAGStation and Chroma (amd64 and arm64), and a sample colle

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/ragstation 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-23", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 60
    line [25, 28, 29, 35, 41, 50, 53, 56, 57, 57]
```

2026-12-07 25 → 2027-01-02 57（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1bf2d83f3ffd` · [字段定义](../../DATASET.md)*
