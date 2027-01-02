# vllm-project/vllm-omni

⭐ 8,781 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/vllm-project/vllm-omni) · [官网](https://docs.vllm.ai/projects/vllm-omni) · 组织维护

**为多模态全模态模型提供高效推理与服务的框架**

vLLM 官方社区于 2025/11 发布的子项目，将 vLLM 的推理能力从文本自回归生成扩展至全模态：覆盖文本、图像、音频、视频与动作数据处理，支持扩散 Transformer 等非自回归架构。提供分阶段流水线执行、AR/DiT 统一分页 KV cache、跨阶段解耦与异步数据传输、张量/流水线/数据/专家并行、流式输出与全双工实时服务，并内置 OpenAI 兼容 API server。以 Python 框架形式发布，版本号与上游 vLLM 对齐。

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

- 扩展 vLLM 至全模态：文本/图像/音频/视频/动作的推理与服务
- AR 与 DiT 统一分页 KV cache 运行时，跨阶段解耦与动态资源分配
- OpenAI 兼容 API server 与全双工实时流式音频服务
- 支持 HuggingFace 上的全模态、TTS、扩散与机器人策略模型

## 适用场景

- 为全模态实时语音对话模型搭建流式推理服务
- 用统一运行时部署图像/视频/音频生成类扩散模型
- 部署机器人策略与动作生成模型进行推理
- 多节点分布式执行大规模多模态推理

## 场景标签

`推理引擎` `多模态` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L26: vLLM was originally designed to support large language models for text-based autoregressive generation tasks. vLLM-
> L29: - **Non-autoregressive Architectures**: extend the AR support of vLLM to Diffusion Transformers (DiT) and other par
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `33ee659bbafd` · [字段定义](../../DATASET.md)*
