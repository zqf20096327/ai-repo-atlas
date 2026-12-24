# mudler/LocalAI

⭐ 51,123 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mudler/LocalAI) · [官网](https://localai.io) · 组织维护

**本地运行开源模型的推理服务器与 AI 助手平台**

LocalAI 是可在自有机器上运行聊天、图像、语音、视频等开源模型的服务器：API 兼容 OpenAI 与 Anthropic 格式，内置 80 多个后端（每个后端独立镜像按需拉取），并带聊天、Agent、文件、团队共享、模型画廊与 Web UI。可在 CPU 或 NVIDIA/AMD/Intel/Apple Silicon/Vulkan 上运行，支持 Docker、Kubernetes 与分布式部署（PostgreSQL+NATS）。安装方式包括安装脚本、Docker Compose 和 macOS/Linux 桌面应用（Windows 实验性）。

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

- 单一 API 覆盖文本、视觉、语音、图像、视频、音乐、嵌入与重排，兼容 OpenAI/Anthropic 格式
- 80+ 后端，其中 19 个为自研 C/C++/GGML 引擎（如 vllm.cpp、parakeet.cpp）
- 支持 CPU、NVIDIA、AMD、Intel、Apple Silicon、Vulkan，无需 GPU
- 分布式模式与 P2P 可将模型分散到多台机器

## 适用场景

- 在自有服务器或笔记本上搭建私有 OpenAI 兼容 API 服务
- 团队内部部署带文件、权限与配额管理的 AI 助手
- 无 GPU 环境下运行 LLM 与语音/图像模型
- 通过 MCP 与工具调用构建可执行操作的 Agent

## 场景标签

`推理引擎` `AI 助手` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L13: **LocalAI** runs open models for chat, images, speech and video on your own machines. The API speaks the OpenAI and
> L17: - **Every kind of model, one API**: text, vision, speech to text, text to speech, images, video, music and sound, e
> L20: LocalAI is a small core with an API, chats and agents, files, collections, team sharing, a model gallery and an MCP

## 星数曲线

```mermaid
xychart-beta
    title "mudler/LocalAI 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 50455 --> 51166
    line [50514, 50543, 50565, 50590, 50600, 50614, 50633, 50654, 50673, 50694, 50713, 50729, 50745, 50786, 50804, 50825, 50843, 50864, 50891, 50907, 50928, 50951, 50970, 51013, 51050, 51087, 51107]
```

2026-11-25 50,514 → 2026-12-24 51,107（+593）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `71882eacd8ed` · [字段定义](../../DATASET.md)*
