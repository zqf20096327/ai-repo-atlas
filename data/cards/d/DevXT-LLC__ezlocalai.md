# DevXT-LLC/ezlocalai

⭐ 100 · C++ · MIT · 推送 2026-11-27 · [GitHub](https://github.com/DevXT-LLC/ezlocalai) · 组织维护

**面向本地部署的 C++ AI 推理服务器，提供 OpenAI 兼容 API**

ezlocalai 的 C++ 实现版本：一个本地 AI 推理服务器，通过 OpenAI 兼容的 HTTP API 提供对话与视觉、 embeddings、语音识别、语音合成、图像/音乐/视频生成及唤醒词训练能力。LLM 推理默认经 llama-server（llama.cpp）本地执行，并与独立的 Rust WorkerRouter 服务协同做集群路由与请求队列。提供 CPU 与 CUDA 两种 Docker Compose 部署路径，带 parity_report 工具对照 Python 参考实现跟踪功能覆盖情况与剩余缺口。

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

- OpenAI 兼容端点覆盖 chat/vision、embeddings、STT、TTS、图像/音乐/视频生成与唤醒词训练
- 默认通过 llama-server 本地运行 LLM 推理，支持 pin 上游 llama.cpp 分支构建
- CPU 与 CUDA 两套 Docker Compose 部署，CPU 基线要求 AVX2/FMA/F16C
- parity_report 工具对照 Python 参考实现检查覆盖并可在有缺口时使构建失败

## 适用场景

- 在内网或本机搭建 OpenAI 兼容的本地推理服务
- 需要语音、图像、视频等多种生成能力的本地一体化部署
- 参与 C++ 重写版与 Python 参考实现的功能对齐与验收测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: ezlocalai is a local AI inference server with an OpenAI-compatible HTTP API:
> L130: - A pluggable `InferenceBackend` interface. The native executable defaults to llama.cpp through `llama-server` for
> L8: WorkerRouter for fleet routing.

## 星数曲线

```mermaid
xychart-beta
    title "DevXT-LLC/ezlocalai 星数(近 3 点)"
    x-axis ["2026-10-27", "2026-11-12", "2026-11-29"]
    y-axis "stars" 98 --> 101
    line [99, 100, 100]
```

2026-10-27 99 → 2026-11-29 100（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `8cdf0d66b6c7` · [字段定义](../../DATASET.md)*
