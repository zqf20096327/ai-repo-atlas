# ebongard/renfield

⭐ 47 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ebongard/renfield) · 个人维护

**自托管语音 AI 助手：本地运行、100+ 工具集成与 RAG 知识库**

基于 FastAPI + React + Ollama 构建的自托管 AI 助手，支持树莓派语音卫星终端（唤醒词/Whisper STT/Piper TTS/SpeechBrain 声纹识别）、10 个 MCP 服务器与 100+ 工具的 ReAct Agent 循环、混合检索 RAG 知识库与知识图谱。全程可在本地硬件运行，无云依赖；面向希望在自己网络内部署语音助手与家庭/办公自动化的自托管用户。提供 Docker Compose 部署，GPU 加速为可选路径。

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

- Raspberry Pi 语音卫星：本地唤醒词、STT、TTS，每间房约 $58
- 10 个 MCP 服务器、100+ 工具、ReAct Agent 多步工具链
- RAG 混合检索（pgvector + BM25，RRF 融合）与知识图谱
- 多房间在场检测：BLE 扫描、声纹识别、Web 认证

## 适用场景

- 在自己网络内搭建不依赖云服务的语音助手
- 上传文档构建带混合检索的本地知识库问答
- 通过语音卫星按房间控制智能家居与播放媒体
- 为多房间场景做在场检测与隐私分级通知

## 场景标签

`语音 Agent` `AI 助手` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: **Self-hosted AI assistant with voice satellites, 100+ tool integrations, and full offline capability.**
> L17: - **10 MCP servers, 100+ tools, Agent Loop** — Weather, search, news, calendar, smart home, media, DLNA, documents,
> L18: - **Fully offline, self-hosted, GDPR-friendly** — Runs entirely on your hardware. No cloud dependencies. Your data 

## 星数曲线

```mermaid
xychart-beta
    title "ebongard/renfield 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-25", "2026-11-26", "2026-12-01"]
    y-axis "stars" 38 --> 49
    line [40, 42, 43, 44, 39, 45, 46, 47, 48, 47, 47]
```

2026-10-29 40 → 2026-12-01 47（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `77304d38657f` · [字段定义](../../DATASET.md)*
