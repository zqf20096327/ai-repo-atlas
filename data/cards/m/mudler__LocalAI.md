# mudler/LocalAI

⭐ 50,970 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mudler/LocalAI) · [官网](https://localai.io) · 组织维护

**本地运行各类开源模型的推理引擎，兼容 OpenAI API**

LocalAI 是一个可在自有机器上运行开源模型的引擎：通过 80 余个后端（含自研 C++/GGML 后端）支持文本、视觉、语音、图像、视频、音乐生成、嵌入与重排，API 兼容 OpenAI 与 Anthropic 格式。核心之上提供聊天、Agent（工具/MCP/技能）、文件、知识集合、团队共享与模型画廊，可桌面应用、脚本、容器或 Kubernetes 部署，支持分布式模式与 P2P。无 GPU 可运行，GPU 仅作加速。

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

- 80+ 后端覆盖文本/视觉/语音/图像/视频/音频生成，兼容 OpenAI 与 Anthropic API 格式
- 自研 19 个 C++/GGML 后端，推理无 Python 依赖（vllm.cpp、parakeet.cpp 等）
- 支持 CPU-only、NVIDIA、AMD、Intel、Apple Silicon、Vulkan、Jetson 多类硬件
- 分布式模式（PostgreSQL + NATS）与 P2P 将模型分布到多台机器

## 适用场景

- 在内网或本地机器部署聊天、语音、图像生成的推理服务
- 为团队搭建带用户、角色、配额的共享 AI 工作台
- 在无 GPU 的设备上以 CPU 运行量化模型
- 通过 OpenAI 兼容 API 接入现有应用

## 场景标签

`推理引擎` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L13: **LocalAI** runs open models for chat, images, speech and video on your own machines. The API speaks the OpenAI and
> L17: - **Every kind of model, one API**: text, vision, speech to text, text to speech, images, video, music and sound, e
> L20: LocalAI is a small core with an API, chats and agents, files, collections, team sharing, a model gallery and an MCP

## 星数曲线

```mermaid
xychart-beta
    title "mudler/LocalAI 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 50405 --> 51000
    line [50454, 50474, 50491, 50499, 50514, 50543, 50565, 50590, 50600, 50614, 50633, 50654, 50673, 50694, 50713, 50729, 50745, 50786, 50804, 50825, 50843, 50864, 50891, 50907, 50928, 50951]
```

2026-11-20 50,454 → 2026-12-19 50,951（+497）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9d8ebd40501d` · [字段定义](../../DATASET.md)*
