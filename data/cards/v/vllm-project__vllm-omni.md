# vllm-project/vllm-omni

⭐ 8,761 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/vllm-project/vllm-omni) · [官网](https://docs.vllm.ai/projects/vllm-omni) · 组织维护

**vLLM 社区的全模态模型推理服务框架**

vLLM 社区发布的框架，将 vLLM 的支持范围从文本自回归生成扩展到全模态模型推理与服务：处理文本、图像、音频、视频与动作数据，把 AR 支持延伸到 Diffusion Transformer 等非自回归架构。机制包括基于 OmniConnector 的流水线阶段执行与全分解、跨阶段的 KV 与多模态数据传输、张量/流水线/数据/专家并行、流式输出与 OpenAI 兼容 API 服务器，另提供全双工实时服务。覆盖 Hugging Face 上的全模态、TTS、扩散与机器人策略模型；具体安装步骤需查阅文档。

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

- 将 vLLM 扩展至 Diffusion Transformer 等非自回归架构
- OmniConnector 流水线阶段分解与动态资源分配
- OpenAI 兼容 API 服务器与全双工实时流式服务
- 张量/流水线/数据/专家并行分布式推理

## 适用场景

- 为全模态模型（文本/图像/音频/视频）搭建推理服务
- 部署 TTS、扩散模型或机器人策略模型的服务端
- 需要全双工实时语音输入输出的交互式应用后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: - [2025/11] vLLM community officially released vllm-project/vllm-omni in order to support omni-modality models serv
> L26: vLLM was originally designed to support large language models for text-based autoregressive generation tasks. vLLM-
> L46: - OpenAI-compatible API server

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-omni 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8000 --> 8830
    line [8069, 8094, 8119, 8137, 8167, 8195, 8253, 8279, 8316, 8340, 8367, 8381, 8401, 8363, 8378, 8406, 8427, 8465, 8498, 8528, 8556, 8582, 8604, 8632, 8727, 8761, 8761]
```

2026-12-03 8,069 → 2027-01-02 8,761（+692）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1b1e46f945a2` · [字段定义](../../DATASET.md)*
