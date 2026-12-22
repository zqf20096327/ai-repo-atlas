# mudler/LocalAI

⭐ 51,050 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/mudler/LocalAI) · [官网](https://localai.io) · 组织维护

**本地运行多模态模型的自托管推理服务器，无需 GPU**

自托管的 AI 推理服务器：在自有机器上以 OpenAI/Anthropic 兼容 API 运行文本、视觉、语音、图像、视频等模型，内置 80 余个后端（多为包装 llama.cpp、vLLM 等引擎，含 19 个自研 C++/GGML 后端），并提供聊天、Agent（工具、MCP、技能）、文件、团队共享、模型画廊与 add-on 库。支持 CPU-only 运行，GPU 加速覆盖 NVIDIA/AMD/Intel/Apple Silicon/Vulkan；提供桌面应用、安装脚本、Docker Compose 与 Kubernetes 等部署方式。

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

- 单一 API（OpenAI/Anthropic 格式）访问文本、语音、图像、视频、embedding 等模型类型
- 80+ 后端架构，后端按需以独立镜像拉取，含 19 个无 Python 的自研 C++/GGML 引擎
- CPU 可运行，GPU 加速覆盖 CUDA/ROCm/oneAPI/Metal/Vulkan/Jetson
- 分布式模式（PostgreSQL + NATS）、P2P 与舰队运维面板

## 适用场景

- 在自有服务器上搭建团队内部的多模态模型 API 服务
- 无 GPU 环境下运行 LLM、语音与图像模型
- 为 Agent 应用提供本地 MCP 服务端与工具执行环境
- 通过 Docker/Kubernetes 集群分发部署模型服务

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L13: **LocalAI** runs open models for chat, images, speech and video on your own machines. The API speaks the OpenAI and
> L20: LocalAI is a small core with an API, chats and agents, files, collections, team sharing, a model gallery and an MCP

## 星数曲线

```mermaid
xychart-beta
    title "mudler/LocalAI 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 50444 --> 51105
    line [50499, 50514, 50543, 50565, 50590, 50600, 50614, 50633, 50654, 50673, 50694, 50713, 50729, 50745, 50786, 50804, 50825, 50843, 50864, 50891, 50907, 50928, 50951, 50970, 51013, 51050]
```

2026-11-23 50,499 → 2026-12-22 51,050（+551）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `00b4e66c20da` · [字段定义](../../DATASET.md)*
