# Forkfield/grillkit

⭐ 13 · Python · NOASSERTION · 推送 2026-11-24 · [GitHub](https://github.com/Forkfield/grillkit) · 组织维护

**自托管语音技术面试训练器：理论问答+编程实练+实时评分**

FastAPI/Python 3.12 编写的自托管面试练习平台：从内置 YAML 题库（Python、Kafka、系统设计等轨道，分 junior/middle/senior 级别）生成会话，支持仅理论、仅编程或组合模式；理论题经 AI 打 1–5 分并最多追问 2 次，编程题用 Monaco 编辑器经 Judge0 运行公开测试、提交隐藏测试并获 AI 点评。语音为离线 Whisper 听写、可选 Piper TTS 读题、模型支持时可录 WAV 音频回答。数据存本地 SQLite 与 data/ 目录，通过 Docker Compose 部署，LLM 走任意 OpenAI 兼容 API（云或本地）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化会话：轨道/级别/选题规划，逐题 1–5 评分与最多 2 次追问
- 编程模式集成 Judge0：公开测试 Run、隐藏测试 Submit 加 AI 反馈
- 离线 Whisper 听写与可选 Piper TTS 读题、音频回答
- 会话历史 Dashboard、已知题标记与排除、每轮可选计时器

## 适用场景

- 求职前按题库做模拟技术面试并查看逐题评分复盘
- 用本地模型离线练习，面试记录不出本机
- 标记已掌握的题目，后续会话自动排除
- 开启计时器模拟真实面试的时间压力

## 场景标签

 · 领域:教育/求职训练工具

## 证据(README 行号)

> L7: Open-source AI technical interview trainer. Practice **theory Q&A**, **live coding**, or **both in one session** fro
> L24: |Where data lives|Vendor cloud|**Self-hosted**: SQLite + `data/` on your machine; use **Ollama**, vLLM, or any Open
> L68: - **Theory** — WebSocket Q&A, AI scoring 1–5, up to 2 follow-ups per question

## 星数曲线

```mermaid
xychart-beta
    title "Forkfield/grillkit 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `582b22464929` · [字段定义](../../DATASET.md)*
