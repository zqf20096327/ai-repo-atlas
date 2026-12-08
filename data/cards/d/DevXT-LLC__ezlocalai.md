# DevXT-LLC/ezlocalai

⭐ 100 · C++ · MIT · 推送 2026-12-08 · [GitHub](https://github.com/DevXT-LLC/ezlocalai) · 组织维护

**本地 AI 推理服务器，提供 OpenAI 兼容 API**

以 OpenAI 兼容 HTTP API 暴露的本地 AI 推理服务器，本仓库是其 C++17 实现，替换原 Python worker 并接入 Rust WorkerRouter 做机群路由。通过原生 llama.cpp 提供本地 LLM 与嵌入推理，覆盖 chat/vision、嵌入、语音转文字、文字转语音、图像、音乐、视频生成及唤醒词训练。需从源码用 CMake 编译，Docker 提供 CPU 与 CUDA 两种 compose 部署；CPU 基线要求 AVX2/FMA/F16C，ROCm、多 GPU、Jetson 等硬件验证仍在进行。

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

- OpenAI 兼容 API 覆盖 chat/vision、嵌入、STT、TTS、图像、音乐、视频生成
- 通过原生 llama.cpp 运行本地 LLM 与嵌入推理
- C++17 实现，含 C ABI、请求队列与 Rust WorkerRouter 机群路由注册
- Docker Compose 提供 CPU 与 CUDA 两种部署路径

## 适用场景

- 在本地或内网部署 OpenAI 风格端点的推理服务
- 需要本地语音、图像、视频生成能力的自托管场景
- 多 worker 机群下的模型推理路由部署

## 场景标签

`推理引擎` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: ezlocalai is a local AI inference server with an OpenAI-compatible HTTP API:
> L6: LLM and embedding inference through native llama.cpp. It replaces the Python
> L130: - A pluggable `InferenceBackend` interface. The native executable defaults to llama.cpp through `llama-server` for

## 星数曲线

```mermaid
xychart-beta
    title "DevXT-LLC/ezlocalai 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-12-08"]
    y-axis "stars" 98 --> 101
    line [99, 100, 100]
```

2026-11-08 99 → 2026-12-08 100（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `4fc726e16972` · [字段定义](../../DATASET.md)*
