# sgl-project/sglang-omni

⭐ 2,234 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护

**面向全模态/语音/TTS 模型的多阶段推理服务运行时**

多阶段模型服务运行时，将生成过程建模为预处理、编码器、自回归引擎、talker、解码器、vocoder 等协调阶段，负责流水线拓扑、阶段生命周期、阶段间传输（shared-memory/NCCL/NIXL/Mooncake）与 OpenAI 兼容 API 面，并组合 SGLang 执行自回归调度。服务对象包括全双工对话、级联语音助手、语音生成/转录/翻译、音乐与图像视频生成等模型。默认后端为 NVIDIA CUDA，Intel GPU 与 Apple Silicon 亦有支持路径。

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

- Stage–Process–GPU（SPG）拓扑在不改模型的情况下分组部署阶段到 GPU
- OpenAI 兼容端点覆盖多模态聊天、语音生成、流式语音与转录
- 级联语音助手编排（ASR→LLM→TTS）含 VAD、打断与对话历史
- 支持全双工实时对话模型经 /v1/realtime 服务

## 适用场景

- 为语音助手部署 ASR、LLM、TTS 的流式级联服务
- 以 OpenAI 兼容接口提供 TTS 与语音转录能力
- 在 Intel Arc GPU 上端到端服务全模态与语音模型
- 构建支持打断与全双工的实时语音对话应用

## 场景标签

`推理引擎` `语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L41: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L46: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1786 --> 2274
    line [1826, 1838, 1869, 1885, 1907, 1922, 1935, 1942, 1954, 1961, 1966, 1982, 1996, 2003, 2009, 2013, 2016, 2025, 2034, 2044, 2056, 2145, 2175, 2200, 2204, 2234]
```

2026-11-19 1,826 → 2026-12-18 2,234（+408）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f7a109bf2b83` · [字段定义](../../DATASET.md)*
