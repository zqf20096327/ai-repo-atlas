# vllm-project/vllm-neuron

⭐ 75 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/vllm-project/vllm-neuron) · 组织维护

**在 AWS Trainium/Inferentia 硬件上运行 vLLM 的后端插件**

vLLM 官方组织下的社区维护硬件插件，通过为 vLLM 扩展 Neuron 后端，使其在 AWS Trainium/Inferentia 实例上以相同的 vLLM API 与配置提供 LLM 推理服务。从源码 pip 安装并同时装入 Neuron SDK；提供连续批处理、OpenAI 兼容 API、多种并行策略、FP8/MXFP4 量化、推测解码（EAGLE3/MTP）与多模态输入，支持模型经端到端正确性与性能测试验证，版本号跟随所适配的 vLLM 版本。面向在 AWS Neuron 硬件上部署推理服务的工程师。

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

- 为 vLLM 提供 Neuron 后端，沿用相同 vLLM API 与配置
- 支持张量/序列/数据/专家等多种并行策略与 FP8、MXFP4 量化
- 支持推测解码（EAGLE3、MTP）、LoRA 适配器与结构化输出
- 测试模型清单（Llama 3、GPT-OSS、Qwen3 系列）含正确性与性能验证

## 适用场景

- 在 AWS Trainium/Inferentia 实例上部署大模型推理服务
- 复用现有 vLLM OpenAI 兼容 API 迁移到 Neuron 硬件
- 按官方 model-recipes 查找经测试的模型部署配置

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: The vLLM Neuron plugin is the recommended serving solution for large language models on AWS Trainium. It extends vLL
> L7: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-neuron 星数(近 11 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-23", "2026-11-28", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 64 --> 76
    line [65, 66, 67, 68, 69, 70, 71, 72, 73, 75, 75]
```

2026-11-12 65 → 2026-12-11 75（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `20ab310fdad5` · [字段定义](../../DATASET.md)*
