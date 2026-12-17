# mudler/LocalAI

⭐ 50,928 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mudler/LocalAI) · [官网](https://localai.io) · 组织维护

**本地运行各类开源模型的推理服务器：兼容 OpenAI API**

LocalAI 是一个自托管的 AI 引擎，在用户自己的机器上运行聊天、图像、语音、视频等模型，API 同时提供 OpenAI 与 Anthropic 两种格式，内置聊天、Agent、文件、团队共享与模型画廊。核心服务通过 80 余个后端接入 llama.cpp、vLLM 等引擎，其中 19 个为自研 C++/GGML 后端，推理无需 Python。提供脚本、Docker Compose、桌面应用与 Kubernetes 等安装方式，支持 CPU 运行、GPU 加速与分布式部署，MIT 许可。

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

- 一套 API 以 OpenAI 与 Anthropic 格式调用 80+ 后端，覆盖文本、语音、图像、视频生成
- 19 个自研 C++/GGML 后端（vllm.cpp、parakeet.cpp 等），推理不依赖 Python
- CPU 可运行，支持 NVIDIA/AMD/Intel/Apple Silicon/Vulkan 加速与分布式模式
- 提供桌面应用、模型画廊、MCP 客户端与服务器、Add-ons 库

## 适用场景

- 在内网服务器上为团队提供不外传数据的模型 API
- 无 GPU 的笔记本或 CPU 服务器上运行聊天与语音模型
- 部署带用户、角色、配额的团队级 AI 工作台
- 按需从画廊加载 Hugging Face 模型并自动拉取对应后端镜像

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **LocalAI** runs open models for chat, images, speech and video on your own machines. The API speaks the OpenAI and
> L17: - **Every kind of model, one API**: text, vision, speech to text, text to speech, images, video, music and sound, e
> L20: LocalAI is a small core with an API, chats and agents, files, collections, team sharing, a model gallery and an MCP

## 星数曲线

```mermaid
xychart-beta
    title "mudler/LocalAI 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 50371 --> 50955
    line [50419, 50440, 50454, 50474, 50491, 50499, 50514, 50543, 50565, 50590, 50600, 50614, 50633, 50654, 50673, 50694, 50713, 50729, 50745, 50786, 50804, 50825, 50843, 50864, 50891, 50907]
```

2026-11-18 50,419 → 2026-12-17 50,907（+488）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9c85432fdf75` · [字段定义](../../DATASET.md)*
