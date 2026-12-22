# DevXT-LLC/ezlocalai

⭐ 100 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/DevXT-LLC/ezlocalai) · 组织维护

**本地 AI 推理服务器：OpenAI 兼容接口跑多模态模型**

以 C++17 实现的本地 AI 推理服务器，通过 OpenAI 兼容 HTTP API 提供 chat/vision、embeddings、语音转文本、文本转语音、图像、音乐与视频生成及唤醒词训练；LLM 推理默认经原生 llama.cpp（llama-server），并与独立的 Rust WorkerRouter 配合做机群路由。提供 CPU 与 CUDA 两套 Docker Compose 部署，或从源码用 CMake 构建；CPU 基线要求 AVX2/FMA/F16C。本仓库是 ezlocalai Python worker 的 C++ 替代实现，附 parity 检查工具跟踪与 Python 版的功能对齐进度。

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

- OpenAI 兼容端点覆盖 chat/vision、embeddings、STT/TTS、图像/音乐/视频生成
- 内置 llama.cpp 管理工具，可更新、构建并固定上游分支/标签
- CPU 与 CUDA 两套 Docker Compose 镜像，含 Whisper STT 与 Qwen TTS
- parity_report 工具对照 Python 参考实现输出覆盖率并可强制构建失败

## 适用场景

- 在本机或机群上部署 OpenAI 兼容的多模态推理服务
- 用 Docker 快速起 CPU 或 CUDA 后端的本地模型服务
- 跟踪 C++ 重写版与原 Python 实现的功能对齐状态

## 场景标签

`语音合成` `视频生成` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: ezlocalai is a local AI inference server with an OpenAI-compatible HTTP API:
> L7: ezlocalai worker and registers with the Rust
> L130: - A pluggable `InferenceBackend` interface. The native executable defaults to llama.cpp through `llama-server` for

## 星数曲线

```mermaid
xychart-beta
    title "DevXT-LLC/ezlocalai 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 99 --> 101
    line [100, 100]
```

2026-11-23 100 → 2026-12-22 100（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `7b4ca9400df1` · [字段定义](../../DATASET.md)*
