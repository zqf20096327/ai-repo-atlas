# estatic/rustmad

⭐ 12 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/estatic/rustmad) · 个人维护 · 中文 README

**自托管离线知识库+本地 AI 助手：RAG 问答带出处**

用 Rust 编写的自托管知识库，将 Kiwix/ZIM（Wikipedia 等）、用户上传的 Markdown/PDF/音视频（whisper.cpp 转写）存储在本地，通过磁盘索引（tantivy/IVF int8）或 Qdrant 提供语义+BM25 混合检索（RRF 合并），本地 LLM（Ollama 或 OpenAI 兼容服务）结合检索内容回答并给出可点击的来源链接；附带助手策展的 Wiki、文章翻译、可选 SearXNG 网络搜索、离线地图与路线规划组件、Meshtastic BBS 组件。通过 Docker Compose、systemd/launchd 本地服务或 FreeBSD jails 三种模式安装。早期阶段，macOS/Windows 本地与 Docker 模式未端到端测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合检索（嵌入+BM25，RRF 合并），磁盘/Qdrant 索引可双向迁移
- 本地 LLM 回答附带来源链接，内置阅读器一键打开
- 离线地图组件支持区域下载、路线规划、障碍绕行与可打印路书
- Meshtastic BBS 通过直接消息提供库内问答

## 适用场景

- 断网/离网环境（船boat、野外、隔离网络）下查询 Wikipedia 与自有资料
- 家庭服务器/笔记本上自托管个人知识库，数据不出本机
- 对助手每条回答核对出处
- 通过 Meshtastic 网络远程向知识库提问

## 场景标签

`AI 助手` `知识库管理` `RAG` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L3: **An offline knowledge library with an AI assistant.** rustmad keeps encyclopedias, books, your own documents and me
> L25: |Library|ZIM archives (Wikipedia, Wikibooks, …) via Kiwix; upload of Markdown, HTML, PDF, audio and video (speech i
> L26: |Search|Hybrid search: by meaning (embeddings) and by words (BM25, Russian and English stemming), merged with RRF. 
> L27: |Assistant|Chat with the library (ZeroClaw agent + MCP tools); sessions with memory; sources of each answer; an ope

## 星数曲线

```mermaid
xychart-beta
    title "estatic/rustmad 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4 --> 13
    line [5, 7, 8, 9, 10, 11, 12, 12]
```

2026-12-12 5 → 2026-12-23 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0448c9552abc` · [字段定义](../../DATASET.md)*
