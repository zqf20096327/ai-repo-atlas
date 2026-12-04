# runpod-workers/worker-vllm

⭐ 474 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/runpod-workers/worker-vllm) · 组织维护

**RunPod 无服务器端点的 vLLM 部署模板，OpenAI 兼容**

RunPod 平台的 LLM 无服务器端点 worker 模板：基于官方 vLLM OpenAI 镜像构建，提供三种部署方式（预构建 Docker 镜像、把模型烘焙进镜像、直接用官方 vLLM 镜像做负载均衡）。通过环境变量映射为 vllm serve CLI 参数进行配置，支持 config.yaml 与 VLLM_EXTRA_ARGS 透传；可识别模型不适合 GPU 等启动失败原因，保持在线并向任务返回错误与修复建议。API 层 OpenAI 兼容，改 3 行即可接入现有代码。限定在 RunPod 平台使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 环境变量自动映射为 vllm serve CLI 参数，支持 config.yaml 与 VLLM_EXTRA_ARGS 透传
- OpenAI API 兼容，现有代码改 3 行即可接入
- 识别启动失败原因（模型放不下 GPU 等）并以错误消息回应队列任务
- 预构建镜像与烘焙模型进镜像两种 Docker 部署途径

## 适用场景

- 在 RunPod 无服务器端点上按请求部署 Hugging Face 上的 LLM
- 将现有 OpenAI SDK 代码切换到自部署的 vLLM 端点
- 使用 AWQ/GPTQ 等量化方法部署大上下文模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Deploy OpenAI-Compatible Blazing-Fast LLM Endpoints powered by the vLLM Inference Engine on Runpod Serverless with j
> L43: **Pass any vLLM engine arg** as an environment variable: the worker translates env vars into `vllm serve` CLI flags
> L187: The vLLM Worker is fully compatible with OpenAI's API, and you can use it with any OpenAI Codebase by changing onl

## 星数曲线

```mermaid
xychart-beta
    title "runpod-workers/worker-vllm 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-26", "2026-11-29", "2026-12-04"]
    y-axis "stars" 473 --> 476
    line [474, 475, 474, 474]
```

2026-11-01 474 → 2026-12-04 474（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `b2e3325b7358` · [字段定义](../../DATASET.md)*
