# XHToken/Spark-X2.6

⭐ 948 · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/XHToken/Spark-X2.6) · [官网](https://xhtoken.ai/) · 组织维护

**面向端侧部署的开源小模型系列（4B/1.7B），面向 agent 与编码任务**

XHToken 发布的端侧开源语言模型系列，含 4B 与 1.7B 两个规格，架构沿用 Spark-X2.5，通过 post-training 提升 coding、agent 工具调用、长上下文与多语言能力；提供 none/low/high 三档思考预算配置。README 提供多平台下载（Hugging Face、ModelScope、Ollama），并给出 Transformers、SGLang、vLLM、MLX、llama.cpp、LM Studio、Ollama、Unsloth 等运行方式与部署命令，支持 OpenAI 兼容 API 服务。模型采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 4B 与 1.7B 两个端侧模型规格，Apache 2.0 许可
- 三档可配置思考预算（none/low/high）平衡推理质量与延迟
- README 给出 SGLang/vLLM/MLX/llama.cpp/Ollama/LM Studio 多种运行路径
- 支持 1,048,576 tokens 最大上下文的 OpenAI 兼容 API 服务

## 适用场景

- 在本地设备运行小模型执行 agent 与编码任务
- 在 NVIDIA GPU 或 Ascend NPU 上部署推理服务
- 在 Apple Silicon 上无需 GGUF 转换直接本地推理
- 用 Llama-Factory 微调模型

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L19: Building on the Spark-X2.5, we introduce **Spark-X2.6-4B&1.7B**, the latest generation of our compact, general-purp
> L22: - **Stronger Coding, Agentic, and Long-Context Capabilities**: The models deliver substantial improvements in agent
> L301: The Spark-X2.6 model series is licensed under the Apache 2.0 License.

## 星数曲线

```mermaid
xychart-beta
    title "XHToken/Spark-X2.6 星数(近 23 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 832 --> 958
    line [873, 877, 842, 900, 903, 904, 907, 910, 913, 916, 919, 921, 925, 928, 932, 935, 942, 944, 946, 947, 946, 948, 948]
```

2026-11-01 873 → 2026-12-04 948（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `db38a86f5775` · [字段定义](../../DATASET.md)*
