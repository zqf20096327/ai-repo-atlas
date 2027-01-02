# sgl-project/sglang-omni

⭐ 2,565 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护

**面向 omni/语音/TTS 模型的多阶段服务运行时**

SGLang-Omni 是一个多阶段服务运行时，用于部署 omni、语音与 TTS 模型。它将生成过程建模为预处理、编码器、自回归引擎、talker、解码器、声码器等协调阶段，负责流水线拓扑、阶段生命周期、阶段间传输（共享内存/NCCL/NIXL/Mooncake）与 OpenAI 兼容 API，并在适用场景组合 SGLang 进行自回归调度。支持全双工对话、级联语音助手、语音生成、转写、说话人分离、音乐与图像生成等端点，硬件覆盖 CUDA（默认）、Intel XPU 与实验性 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多阶段运行时：建模为预处理/编码器/自回归引擎/talker/解码器/声码器等协调阶段
- OpenAI 兼容 API：多模态聊天、语音生成、流式语音、转写、实时全双工等端点
- 阶段间数据面支持 shared-memory、NCCL、NIXL、Mooncake 传输后端
- 硬件后端：NVIDIA CUDA（默认）、Intel XPU、实验性 Apple Silicon MPS

## 适用场景

- 部署 omni 与全双工语音模型，提供实时对话服务
- 将 ASR → LLM → TTS 组合为带打断与轮次控制的流式语音助手
- 通过 OpenAI 兼容端点批量提供 TTS、ASR 与说话人分离服务
- 在 Intel Arc GPU 上端到端服务多种语音/omni 模型

## 场景标签

`语音 Agent` `语音合成` `语音识别` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L42: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L47: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s
> L66: |**NVIDIA CUDA**|Supported|Default backend with full model coverage.|

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1941 --> 2607
    line [1996, 2003, 2009, 2013, 2016, 2025, 2034, 2044, 2056, 2145, 2175, 2200, 2204, 2234, 2260, 2282, 2289, 2336, 2343, 2387, 2419, 2455, 2466, 2481, 2540, 2552, 2552]
```

2026-12-03 1,996 → 2027-01-02 2,552（+556）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d1a6d68643c4` · [字段定义](../../DATASET.md)*
