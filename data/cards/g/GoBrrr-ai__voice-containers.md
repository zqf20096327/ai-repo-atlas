# GoBrrr-ai/voice-containers

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/GoBrrr-ai/voice-containers) · 组织维护

**为 Jetson 边缘 GPU 提供开箱即用的语音识别/合成 Docker 镜像与基准测试**

面向 NVIDIA Jetson AGX Orin 与 Thor 的语音容器镜像集：每引擎一个镜像，覆盖 10 个语音识别引擎与 5 个语音合成引擎，均暴露 OpenAI 兼容的 /v1/audio/* API，支持 SSE 流式部分结果与全双工流式传输。镜像基于 CUDA 13.2 SBSA / JetPack 7.2.1 用户空间构建，GPU 驱动从宿主机注入，一个镜像内含 sm_87 与 sm_110a 两套 cubin。项目另提供规范驱动的基准测试框架，按 WER、延迟 p95、RTF、显存峰值等指标给出边缘部署评分，并设独立硬性门槛。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 STT 引擎与 5 个 TTS 引擎，每引擎一个 Docker 镜像，版本固定
- 全镜像提供 OpenAI 兼容 /v1/audio/* API，原装 SDK 可直接对接，线协议经 CI 测试
- SSE 流式部分结果 + 分块 PCM，单 HTTP 契约实现全双工
- 规范驱动的基准评分（WER/latency p95/RTF/VRAM anon peak）与硬性门槛分离

## 适用场景

- 在 Jetson Orin/Thor 上快速部署本地语音识别或合成服务
- 用 OpenAI 兼容 SDK 接入边缘端语音能力
- 对多个语音引擎做 WER、延迟、显存的复现基准对比
- 构建低延迟全双工语音助手流水线

## 场景标签

`语音识别` `语音合成` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10:  Production-ready voice-container images for NVIDIA Jetson edge GPUs — a full streaming
> L33:  🔌&nbsp;OpenAI-compatible API
> L131: ## 🖥️ Supported Hardware

## 星数曲线

```mermaid
xychart-beta
    title "GoBrrr-ai/voice-containers 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 17, 17]
```

2026-12-03 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9640976763ee` · [字段定义](../../DATASET.md)*
