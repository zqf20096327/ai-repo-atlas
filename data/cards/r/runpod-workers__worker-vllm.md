# runpod-workers/worker-vllm

⭐ 474 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/runpod-workers/worker-vllm) · 组织维护

**在 RunPod Serverless 上以 vLLM 部署 OpenAI 兼容 LLM 端点的 worker 模板**

面向 RunPod Serverless 平台的 LLM 推理 worker 模板，基于 vLLM 推理引擎，提供三种部署路径：使用预构建 Docker 镜像部署任意模型、将模型烘焙进镜像构建、或直接部署官方 vLLM 镜像做负载均衡端点。配置通过环境变量或 config.yaml 传入，env 变量名映射为 vllm serve CLI 参数；提供 OpenAI 兼容 API（Chat Completions/Models/Responses/Messages 路由，含流式）。启动失败时向任务返回错误原因而非无限重启，任务在模型加载期间保持排队。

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

- 环境变量自动映射为 vllm serve CLI 参数，支持任意引擎参数透传
- OpenAI API 兼容，改动 3 行即可接入现有 OpenAI 代码库
- 启动失败分类处理：可识别错误返回原因与修复建议，保持 worker 在线
- 支持 AWQ/GPTQ/bitsandbytes 量化与张量并行配置

## 适用场景

- 在 RunPod Serverless 上按需部署 Hugging Face 模型推理端点
- 用现有 OpenAI SDK 代码库无缝切换到自有部署的模型
- 将模型烘焙进 Docker 镜像实现自包含部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Deploy OpenAI-Compatible Blazing-Fast LLM Endpoints powered by the vLLM Inference Engine on Runpod Serverless with j
> L189: The vLLM Worker is fully compatible with OpenAI's API, and you can use it with any OpenAI Codebase by changing onl

## 星数曲线

```mermaid
xychart-beta
    title "runpod-workers/worker-vllm 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-26", "2026-11-29", "2026-12-05"]
    y-axis "stars" 473 --> 476
    line [474, 475, 474, 474]
```

2026-11-02 474 → 2026-12-05 474（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e1081f6c2e61` · [字段定义](../../DATASET.md)*
