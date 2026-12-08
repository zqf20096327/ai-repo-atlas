# vllm-project/vllm-omni

⭐ 8,167 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/vllm-project/vllm-omni) · [官网](https://docs.vllm.ai/projects/vllm-omni) · 组织维护

**面向全模态模型的推理服务框架，扩展 vLLM 的多模态生成能力**

vLLM 官方社区发布的全模态模型服务框架，将 vLLM 原本面向文本自回归生成的设计扩展到文本、图像、音频、视频与动作数据的推理与服务。支持 Diffusion Transformer 等非自回归架构，提供流水线阶段并行执行、OmniConnector 阶段间解耦与动态资源分配、张量/流水线/数据/专家并行、流式输出、全双工实时语音输入输出及 OpenAI 兼容 API 服务。覆盖 Hugging Face 上的全模态、TTS、扩散、机器人策略模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一运行时覆盖文本、音频、图像、视频与动作生成
- 基于 OmniConnector 的全解耦架构与跨阶段动态资源分配
- OpenAI 兼容 API 服务器与流式、全双工实时服务
- 支持张量、流水线、数据、专家四种并行分布式推理

## 适用场景

- 为 Qwen3-Omni、MiniCPM-o 等全模态模型搭建推理服务
- 部署 TTS、图像/视频扩散模型生成服务
- 以 OpenAI 兼容 API 对外提供多模态生成接口
- 服务机器人策略与动作生成模型

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L19: - [2025/11] vLLM community officially released vllm-project/vllm-omni in order to support omni-modality models serv
> L23: vLLM was originally designed to support large language models for text-based autoregressive generation tasks. vLLM-
> L43: - OpenAI-compatible API server

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-omni 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 7575 --> 8220
    line [7628, 7673, 7701, 7723, 7742, 7757, 7770, 7796, 7812, 7835, 7851, 7872, 7890, 7904, 7927, 7961, 7978, 7994, 8007, 8023, 8040, 8069, 8094, 8119, 8137, 8167, 8167]
```

2026-11-08 7,628 → 2026-12-08 8,167（+539）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `979cab24d9ec` · [字段定义](../../DATASET.md)*
