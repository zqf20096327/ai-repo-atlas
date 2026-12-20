# ebongard/renfield

⭐ 47 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ebongard/renfield) · 个人维护

**自托管家庭 AI 助手：语音卫星、工具集成与本地知识库**

以 FastAPI + React + Ollama 构建的完全可离线运行的自托管 AI 助手，覆盖语音卫星硬件（树莓派 Zero 2 W）、15 个 MCP 服务器与 100+ 工具的 ReAct Agent、RAG 知识库（pgvector + BM25 混合检索）、知识图谱、长期记忆、电话接听与传真、会议转录、在室检测等。大多数功能默认关闭，通过环境变量逐项开启；部署支持 Docker Compose 与 Kubernetes，LLM 层可插拔切换到 OpenAI 兼容后端。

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

- 每房间 ~$58 的语音卫星：本地唤醒词、Whisper STT、Piper TTS、说话人识别
- 15 个 MCP 服务器、100+ 工具，ReAct Agent 自主链式调用
- 混合检索 RAG：pgvector 稠密向量 + BM25（RRF 融合），检索按访问层级在 SQL 层过滤
- 完全离线自托管，无云依赖，LLM 层可切换 OpenAI 兼容后端

## 适用场景

- 在家庭内网部署不依赖云服务的语音助手
- 把文档、笔记、记忆统一存入带访问控制的知识库
- 用树莓派卫星在多个房间做本地语音交互
- 接入 Home Assistant/n8n 做智能家居与工作流自动化

## 场景标签

`AI 助手` `语音 Agent` `RAG` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5: **Self-hosted AI assistant with voice satellites, a phone line, 100+ tool integrations, and full offline capability.
> L17: - **15 MCP servers, 100+ tools, Agent Loop** — Weather, search, news, calendar, smart home, media, TV, documents, s
> L89: - **Hybrid search** — dense embeddings (pgvector) + BM25 full-text (German FTS, OR matching), combined via RRF

## 星数曲线

```mermaid
xychart-beta
    title "ebongard/renfield 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-12-20"]
    y-axis "stars" 46 --> 49
    line [47, 48, 47, 47]
```

2026-11-21 47 → 2026-12-20 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9a889e63ca2a` · [字段定义](../../DATASET.md)*
