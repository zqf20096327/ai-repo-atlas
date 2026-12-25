# jonidimo/sfoltire

⭐ 35 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/jonidimo/sfoltire) · [官网](https://jonidimo.github.io/sfoltire/) · 个人维护

**本地 OpenAI 兼容上下文网关：让编码 agent 长会话在单张消费级 GPU 上运行**

用 Rust + PostgreSQL 17 (pgvector) 实现的本地 OpenAI 兼容代理：客户端把 base URL 指向本地 :8083/v1，网关通过 ReFold 高水位折叠历史消息、4 路混合检索（FTS/trigram/向量/PageRank）、双时相 Truth Ledger 标记 VERIFIED_TRUE/FALSIFIED/STALE 等状态来覆盖陈旧上下文，并处理 4K 图片与短视频关键帧。依赖 PostgreSQL 17 + pgvector 和一个 OpenAI 兼容的 embedding 端点；作者声明混合检索为 Top-K 而非全局计数聚合，B4 基准为单次运行（n=1）。提供 Web UI、安装器、Docker Compose 与原生二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 HTTP/SSE 透传网关，保留 json_schema/tools/GBNF 约束解码
- ReFold 高水位上下文折叠与 CoT 剪枝（可配置前缀保留阈值）
- 4 路混合检索（RRF + Personalized PageRank）与双时相 Truth Ledger
- 安装器支持 Full Native 模式（免 Docker、免管理员，便携 PostgreSQL 17）

## 适用场景

- 让 Cline/Roo Code/OpenCode 等编码 agent 在 24 GB 本地 GPU 上跑长上下文会话
- 为本地 LLM（Ollama/LM Studio/llama.cpp/TabbyAPI）加一层上下文压缩代理
- 为 agent 会话建立可验证的持久化记忆与陈旧上下文纠错

## 场景标签

`编码 Agent` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: A local, OpenAI-compatible **Context Gateway**, **4-Leg Hybrid RAG** and **Bi-Temporal Truth Ledger** built in Rust 
> L88:         point every client's OpenAI base URL at http://127.0.0.1:8083/v1
> L87:                 └──► Ollama · LM Studio · llama.cpp · TabbyAPI (:8080 / :1234 / :11434)

## 星数曲线

```mermaid
xychart-beta
    title "jonidimo/sfoltire 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 38
    line [4, 27, 35]
```

2026-12-19 4 → 2026-12-25 35（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3f369539a414` · [字段定义](../../DATASET.md)*
