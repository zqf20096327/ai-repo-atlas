# sgl-project/sglang-omni

⭐ 2,200 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护

**面向开发者的多模态与语音模型多阶段推理服务运行时**

SGLang-Omni 是一个多阶段 serving 运行时，面向 omni、语音和 TTS 模型，将生成过程建模为预处理、编码器、自回归引擎、talker、解码器、vocoder 等协调阶段，负责管线拓扑、阶段生命周期、阶段间传输（shared-memory/NCCL/NIXL/Mooncake）与 OpenAI 兼容 API 层，并与 SGLang 组合完成自回归调度与模型执行。服务范围覆盖多模态对话、全双工实时通话、级联语音助手、语音/音乐生成、音频转录、说话人分离与语音翻译。默认后端为 NVIDIA CUDA，另支持 Intel XPU，Apple Silicon 为实验性。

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

- 多阶段运行时：模型生成拆分为不同计算模式的协调阶段
- OpenAI 兼容端点：多模态 chat、语音生成、流式语音、转录等
- 支持全双工实时对话（/v1/realtime）与级联 ASR→LLM→TTS 语音助手
- NVIDIA CUDA 默认后端，Intel XPU 支持大量模型端到端运行

## 适用场景

- 为语音/TTS/omni 模型搭建生产级推理服务
- 构建流式全双工语音对话或级联语音助手
- 部署音频转录与说话人分离服务
- 通过 OpenAI 兼容 API 提供语音与多模态生成能力

## 场景标签

`语音 Agent` `语音合成` `语音识别` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L38: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L43: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s
> L60: |Backend|Status|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1764 --> 2239
    line [1803, 1816, 1826, 1838, 1869, 1885, 1907, 1922, 1935, 1942, 1954, 1961, 1966, 1982, 1996, 2003, 2009, 2013, 2016, 2025, 2034, 2044, 2056, 2145, 2175, 2200]
```

2026-11-17 1,803 → 2026-12-16 2,200（+397）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2219252663be` · [字段定义](../../DATASET.md)*
