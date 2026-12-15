# runpod-workers/worker-vllm

⭐ 476 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/runpod-workers/worker-vllm) · 组织维护

**在 RunPod Serverless 上部署 vLLM LLM 推理端点的 worker 模板**

RunPod 官方的 Serverless worker 模板，将 vLLM 推理引擎封装为可在 RunPod 上部署的 LLM 端点。配置通过环境变量（映射为 vllm serve CLI 参数）或 config.yaml 完成，支持 AWQ/GPTQ/bitsandbytes 量化、张量并行、自动工具调用解析。提供三种部署路径：预构建 Docker 镜像、含模型的自建镜像、以及直接使用官方 vllm/vllm-openai 镜像做负载均衡。API 完全兼容 OpenAI 接口，改动三行代码即可接入现有 OpenAI 代码库。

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

- 环境变量直接映射 vllm serve CLI 参数，支持 VLLM_EXTRA_ARGS 透传任意引擎参数
- 识别不可恢复的启动失败并以结构化错误应答排队任务，避免无限重启
- 兼容 OpenAI API（Chat Completions/Models/Responses/Messages，含流式）
- 支持 Hugging Face 上 vLLM 支持的任意模型架构，含量化与张量并行配置

## 适用场景

- 在 RunPod Serverless 上按需部署 Hugging Face 模型推理端点
- 以最小改动将现有 OpenAI SDK 代码切换到自托管 vLLM 端点
- 为私有/受限模型（需 HF_TOKEN）搭建无服务器推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # OpenAI-Compatible vLLM Serverless Endpoint Worker
> L3: Deploy OpenAI-Compatible Blazing-Fast LLM Endpoints powered by the vLLM Inference Engine on Runpod Serverless with j
> L189: The vLLM Worker is fully compatible with OpenAI's API, and you can use it with any OpenAI Codebase by changing onl

## 星数曲线

```mermaid
xychart-beta
    title "runpod-workers/worker-vllm 星数(近 6 点)"
    x-axis ["2026-11-16", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 473 --> 477
    line [474, 475, 474, 475, 476, 476]
```

2026-11-16 474 → 2026-12-15 476（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6be12397d21b` · [字段定义](../../DATASET.md)*
