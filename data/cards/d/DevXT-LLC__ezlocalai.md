# DevXT-LLC/ezlocalai

⭐ 100 · C++ · MIT · 推送 2026-12-08 · [GitHub](https://github.com/DevXT-LLC/ezlocalai) · 组织维护

**本地 AI 推理服务器：为开发者提供 OpenAI 兼容端点**

ezlocalai 是一个本地 AI 推理服务器，通过 OpenAI 兼容的 HTTP API 提供聊天、视觉、嵌入、语音识别、语音合成、图像、音乐与视频生成以及唤醒词训练。本仓库是其 C++17 实现，通过原生 llama.cpp 执行本地 LLM 与嵌入推理，配合独立的 Rust WorkerRouter 做集群路由；提供 CPU 与 CUDA 两套 Docker Compose 部署，并与 Python 版 worker 保持行为一致性（parity gate 检查）。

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

## 能力要点

- OpenAI 兼容端点：chat/vision、嵌入、STT、TTS、图像、音乐、视频生成
- 原生 llama.cpp 执行本地 LLM 与嵌入推理，可锁定上游分支/标签构建
- CPU 与 CUDA 两套 Docker Compose 部署，含 Whisper STT 与 Qwen TTS
- parity_report 工具对照 Python 参考实现检查功能覆盖并强制门禁

## 适用场景

- 在本地或内网跑一个 OpenAI 兼容的多模态推理服务器
- GPU 不可用时用 CPU Docker 部署（需 AVX2/FMA/F16C）
- 为 Rust WorkerRouter 集群提供 worker 节点与反向隧道

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: ezlocalai is a local AI inference server with an OpenAI-compatible HTTP API:
> L6: LLM and embedding inference through native llama.cpp. It replaces the Python
> L124: This repository is the C++ implementation of ezlocalai. The replacement target is the Python worker's behavior wit

## 星数曲线

```mermaid
xychart-beta
    title "DevXT-LLC/ezlocalai 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-12-10"]
    y-axis "stars" 98 --> 101
    line [99, 100, 100]
```

2026-11-11 99 → 2026-12-10 100（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `98c4cf8d06ff` · [字段定义](../../DATASET.md)*
