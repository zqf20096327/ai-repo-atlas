# sgl-project/sglang-omni

⭐ 2,540 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护 · 中文 README

**面向语音/多模态模型的高性能多阶段推理服务运行时**

SGLang-Omni 是一个服务 omni、语音与 TTS 模型的多阶段推理运行时，负责流水线拓扑、阶段生命周期、阶段间传输（共享内存、NCCL、NIXL、Mooncake）与 OpenAI 兼容 API，并在适用场景与 SGLang 组合完成自回归调度与模型执行。服务范围覆盖全双工对话、级联语音助手、语音生成与转录、说话人分离、语音翻译及音乐/图像/视频生成。面向部署与推理系统的开发者。硬件方面 CUDA 为默认后端，Intel XPU 受支持，Apple Silicon 为实验性。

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

- 多阶段运行时：预处理、编码器、自回归引擎、talker、解码器、vocoder 等阶段协调编排
- Stage–Process–GPU（SPG）拓扑可在不改模型的情况下分组放置到 GPU
- OpenAI 兼容端点：多模态聊天、语音生成、流式语音、转录、realtime 全双工
- Day-0 支持多款 TTS/ASR/Omni 模型（Fish Audio、Higgs Audio、MiniMax Music 3、Qwen3-ASR 等）

## 适用场景

- 为全双工语音对话模型搭建低延迟服务
- 级联组合 ASR→LLM→TTS 构建语音助手
- 批量与流式 TTS 语音生成服务部署
- 部署语音转录与说话人分离服务

## 场景标签

`语音 Agent` `语音合成` `语音识别` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L41: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L43: - **Multi-stage runtime**: SGLang-Omni models generation as coordinated stages: preprocessing, encoders, autoregres
> L46: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1909 --> 2597
    line [1966, 1982, 1996, 2003, 2009, 2013, 2016, 2025, 2034, 2044, 2056, 2145, 2175, 2200, 2204, 2234, 2260, 2282, 2289, 2336, 2343, 2387, 2419, 2455, 2466, 2481, 2540]
```

2026-12-01 1,966 → 2026-12-31 2,540（+574）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c6e2d466dd06` · [字段定义](../../DATASET.md)*
