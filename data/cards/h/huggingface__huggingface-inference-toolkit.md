# huggingface/huggingface-inference-toolkit

⭐ 100 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/huggingface/huggingface-inference-toolkit) · [官网](https://ui.endpoints.huggingface.co/) · 组织维护

**面向开发者、以容器形式部署 Transformers 模型的推理服务工具包**

Hugging Face 官方的模型服务工具包：将 Transformers、Sentence Transformers、Diffusers 模型封装为容器提供推理服务，内置预处理、预测与后处理流程，可通过仓库内 handler.py 与 requirements.txt 自定义推理逻辑。支持通过 HF_MODEL_ID/HF_TASK 等环境变量从 Hub 加载模型，以 uvicorn 本地运行或构建 CPU/GPU 容器，并适配 Vertex AI 与 AWS Inferentia2 部署，在 Hugging Face Inference Endpoints 中作为默认选项使用。安装采用 git clone 源码加 pip install -e 方式，LLM 部署建议使用 Neuronx TGI。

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

- 为 Transformers、Sentence Transformers、Diffusers 提供默认预处理/预测/后处理
- handler.py 自定义推理逻辑与依赖（requirements.txt）
- 支持 Vertex AI 环境变量自动检测与 AWS Inferentia2 部署
- UNLOAD_IDLE/IDLE_TIMEOUT 等 worker 空闲卸载与多进程服务配置

## 适用场景

- 将 Transformers 模型以 API 服务形式部署到 CPU/GPU 容器
- 在 Vertex AI 或 AWS Inferentia2 上部署 Hugging Face 模型
- 需要自定义推理前后处理流程的自定义 handler 场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Hugging Face Inference Toolkit is for serving 🤗 Transformers models in containers. This library provides default pre

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/huggingface-inference-toolkit 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-26", "2026-12-02", "2026-12-11"]
    y-axis "stars" 97 --> 101
    line [98, 99, 100, 100]
```

2026-11-12 98 → 2026-12-11 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `111257a257a9` · [字段定义](../../DATASET.md)*
