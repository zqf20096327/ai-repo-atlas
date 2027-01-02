# mudler/LocalAI

⭐ 51,253 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mudler/LocalAI) · [官网](https://localai.io) · 组织维护

**本地运行多类开源模型的推理服务器，OpenAI/Anthropic 兼容 API**

自托管推理服务器与桌面应用：在本机或 Kubernetes 上运行文本、视觉、语音、图像、视频等开源模型，API 兼容 OpenAI 与 Anthropic 格式，内含 80 余个后端（自研 19 个 C++/GGML 引擎），并叠加聊天、agent、文件、团队共享、模型 gallery 与 MCP 客户端/服务端。支持分布式模式（PostgreSQL + NATS）与 P2P，无需 GPU，仅 CPU 亦可运行。MIT 许可，品牌资产除外。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 48,256 位贡献者
- 涨星:近 1 天 **+28**(自 20261016 起算)
- 平台:MACOS · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- OpenAI 与 Anthropic 兼容 API，覆盖文本/语音/图像/视频/embedding/rerank
- 80+ 后端，其中 19 个自研 C++/GGML 引擎无 Python 推理依赖
- 支持 CPU、NVIDIA、AMD、Intel、Apple Silicon、Vulkan、Jetson
- 模型 gallery 与后端 gallery，按需拉取后端镜像

## 适用场景

- 在自有机器上本地运行 LLM 与多模态模型
- 为团队提供自托管的聊天、文件与 agent 平台
- 在无 GPU 或受限硬件环境部署推理服务
- 通过 Kubernetes 与分布式模式扩展开源模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: **LocalAI** runs open models for chat, images, speech and video on your own machines. The API speaks the OpenAI and
> L19: - **Every kind of model, one API**: text, vision, speech to text, text to speech, images, video, music and sound, e
> L22: LocalAI is a small core with an API, chats and agents, files, collections, team sharing, a model gallery and an MCP

## 星数曲线

```mermaid
xychart-beta
    title "mudler/LocalAI 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 50615 --> 51311
    line [50673, 50694, 50713, 50729, 50745, 50786, 50804, 50825, 50843, 50864, 50891, 50907, 50928, 50951, 50970, 51013, 51050, 51087, 51107, 51123, 51145, 51156, 51174, 51222, 51247, 51253, 51253]
```

2026-12-04 50,673 → 2027-01-02 51,253（+580）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d565ef09bfec` · [字段定义](../../DATASET.md)*
