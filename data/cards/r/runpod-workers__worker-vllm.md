# runpod-workers/worker-vllm

⭐ 476 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/runpod-workers/worker-vllm) · 组织维护

**在 RunPod Serverless 上以 vLLM 部署 LLM 端点的 worker 模板**

面向 RunPod Serverless 平台的 vLLM 部署 worker 模板，面向需要自建 LLM API 端点的开发者。提供三种部署路径：使用预构建 Docker 镜像、将模型打包进镜像自建、或直接使用官方 vLLM 镜像做负载均衡端点。配置通过环境变量或 config.yaml 传递给 `vllm serve`，环境变量自动映射为 vLLM CLI 标志，不认识的参数可用 VLLM_EXTRA_ARGS 追加。启动失败时识别不可恢复的错误（显存不足、缺 HF_TOKEN 等）并以错误消息应答队列任务而非无限崩溃循环；兼容 OpenAI API 格式，改动 3 行代码即可接入现有 OpenAI 代码库。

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

- 环境变量自动转换为 vllm serve CLI 标志，支持 config.yaml 配置文件
- 启动失败分类处理：不可恢复错误以错误消息应答任务，其他错误保持重试
- OpenAI API 兼容，支持 Chat Completions、Models、Responses、Messages 路由与流式输出
- 支持通过 TENSOR_PARALLEL_SIZE 多 GPU 并行与 awq/gptq/bitsandbytes 量化

## 适用场景

- 在 RunPod Serverless 上按用量部署 Hugging Face 上的 LLM 推理端点
- 用最小改动将现有 OpenAI SDK 代码切换到自部署的 vLLM 端点
- 需要为推理端点配置量化、上下文长度、并发数等 vLLM 参数

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Deploy OpenAI-Compatible Blazing-Fast LLM Endpoints powered by the vLLM Inference Engine on Runpod Serverless with j
> L9: > Want a **load balancing** endpoint (direct HTTP, no job queue)? You don't need this worker — deploy the official v
> L189: The vLLM Worker is fully compatible with OpenAI's API, and you can use it with any OpenAI Codebase by changing onl

## 星数曲线

```mermaid
xychart-beta
    title "runpod-workers/worker-vllm 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-21"]
    y-axis "stars" 473 --> 477
    line [474, 475, 474, 475, 476, 476]
```

2026-11-22 474 → 2026-12-21 476（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `75c5778c59bb` · [字段定义](../../DATASET.md)*
