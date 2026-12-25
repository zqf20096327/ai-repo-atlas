# vllm-project/vllm-neuron

⭐ 77 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/vllm-project/vllm-neuron) · 组织维护

**vLLM 的 AWS Neuron 硬件插件：在 Trainium/Inferentia 上提供 LLM 推理服务**

vLLM 的 Neuron 后端插件，为 AWS Trainium/Inferentia 实例上的大模型推理服务扩展 vLLM，提供与 vLLM 相同的 API 与配置体系。支持连续批处理、OpenAI 兼容 API、张量/序列/数据并行、Paged KV cache、前缀缓存、结构化输出、工具调用、LoRA 适配器、多模态输入（图像/视频/音频）、EAGLE3/MTP 投机解码及 BF16/FP8/MXFP4 量化。模型实现直接位于插件内，0.21.0+ 版本不再依赖 NxD Inference；0.5.x 版本处于维护状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扩展 vLLM 增加 Neuron 后端，提供相同的 vLLM API 与配置
- 支持 OpenAI 兼容 API、结构化输出、工具调用与多模态输入
- 支持张量/序列/数据/专家并行与 Paged KV cache、前缀缓存
- 提供已验证模型清单（Llama 3、GPT-OSS、Qwen3 系列等）与兼容矩阵

## 适用场景

- 在 AWS Trainium 实例上部署开源大模型推理服务
- 将已有 vLLM 服务迁移到 Neuron 硬件后端
- 需要 OpenAI 兼容 API 的多模态与音频模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: The vLLM Neuron plugin is the recommended serving solution for large language models on AWS Trainium. It extends vLL
> L7: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-neuron 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-23", "2026-12-25"]
    y-axis "stars" 68 --> 78
    line [69, 70, 71, 72, 73, 75, 76, 77, 77]
```

2026-11-26 69 → 2026-12-25 77（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9ca1d41f9538` · [字段定义](../../DATASET.md)*
