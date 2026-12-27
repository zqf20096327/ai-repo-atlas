# sgl-project/sglang-omni

⭐ 2,481 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护

**多阶段推理运行时，服务全模态、语音与 TTS 模型**

SGLang-Omni 是面向全模态、语音与 TTS 模型的多阶段服务运行时：将生成过程拆分为预处理、编码器、自回归引擎、talker、解码器、vocoder 等阶段，由运行时管理流水线拓扑、阶段生命周期、阶段间数据传输与 OpenAI 兼容 API，并与 SGLang 组合完成自回归调度与模型执行。支持全双工对话、级联语音助手、语音生成、转写、说话人分离、语音翻译、音乐与图像视频生成等模型。面向部署与推理系统的开发者。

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

- 多阶段运行时：以协调阶段建模生成过程（编码器/自回归引擎/vocoder 等）
- OpenAI 兼容端点覆盖多模态聊天、语音生成、流式语音与转写
- 阶段间数据面支持 shared-memory、NCCL、NIXL、Mooncake 传输后端
- 支持 NVIDIA CUDA（默认）、Intel XPU 与 Apple Silicon（实验性）后端

## 适用场景

- 为语音助手部署 ASR→LLM→TTS 级联流式服务
- 通过 /v1/audio/speech 提供多款 TTS 模型的语音生成 API
- 部署全双工实时语音对话服务（/v1/realtime）
- 提供音频转写与说话人分离服务

## 场景标签

`推理引擎` `语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L41: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L46: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1903 --> 2517
    line [1954, 1961, 1966, 1982, 1996, 2003, 2009, 2013, 2016, 2025, 2034, 2044, 2056, 2145, 2175, 2200, 2204, 2234, 2260, 2282, 2289, 2336, 2343, 2387, 2419, 2455, 2466]
```

2026-11-28 1,954 → 2026-12-27 2,466（+512）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `84bb1c3563b3` · [字段定义](../../DATASET.md)*
