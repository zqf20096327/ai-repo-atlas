# huggingface/huggingface-inference-toolkit

⭐ 100 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/huggingface/huggingface-inference-toolkit) · [官网](https://ui.endpoints.huggingface.co/) · 组织维护

**为开发者提供 Transformers 系模型的容器化推理服务工具包**

以容器方式部署并服务 🤗 Transformers、diffusers 与 Sentence Transformers 模型的推理服务库：内置默认的预处理、预测与后处理流程，通过 HF_MODEL_ID/HF_TASK 环境变量从 Hub 加载模型或挂载本地模型目录，以 uvicorn/Starlette 提供 HTTP API，请求/响应结构与 Inference API 一致。支持自定义 handler.py 扩展推理逻辑与额外依赖。它是 Inference Endpoints 的默认后端，另提供 Vertex AI 环境变量自动检测与 AWS Inferentia2（Neuron 编译）部署路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Transformers/diffusers/Sentence Transformers 的预处理、预测与后处理
- handler.py 自定义推理与 requirements.txt 额外依赖
- CPU/GPU/Inferentia2 容器镜像与 Vertex AI 环境变量自动检测
- 按任务白名单校验 parameters，未知参数返回 400 并列出可选项

## 适用场景

- 把 Transformers 模型打包成容器在云上提供推理 API
- 在 Vertex AI 或 Inference Endpoints 上部署 Hugging Face 模型
- AWS Inferentia2 实例上部署编译后的模型
- 通过自定义 handler.py 接入非默认的推理流程

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Hugging Face Inference Toolkit is for serving 🤗 Transformers models in containers. This library provides default pre
> L79: The Hugging Face Inference Toolkit is also supported on Vertex AI, based on Custom container requirements for predi
> L124: The Hugging Face Inference Toolkit provides support for deploying Hugging Face on AWS Inferentia2. To deploy a mod

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/huggingface-inference-toolkit 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-31"]
    y-axis "stars" 98 --> 101
    line [99, 100, 100]
```

2026-12-01 99 → 2026-12-31 100（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0560fa5c1188` · [字段定义](../../DATASET.md)*
