# sgl-project/sglang-omni

⭐ 2,289 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护

**面向全模态/语音/TTS 模型的多阶段推理服务运行时**

SGLang-Omni 是面向 omni、语音与 TTS 模型的多阶段 serving runtime，将生成过程建模为预处理、编码器、自回归引擎、talker、vocoder 等协调阶段，负责管线拓扑、阶段生命周期、阶段间传输（共享内存/NCCL/NIXL/Mooncake）与 OpenAI 兼容 API 层，并在适用处与 SGLang 组合完成自回归调度。面向部署语音对话、语音合成、转录、全双工会话等服务的开发者，硬件覆盖 NVIDIA CUDA（默认）、Apple Silicon（实验）与 Intel XPU。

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

- 多阶段运行时：管线拓扑、阶段生命周期与阶段间传输统一管理
- OpenAI 兼容端点：多模态聊天、语音生成、流式语音、转录、实时会话
- SPG 拓扑可将模型阶段分组到进程并放置到 GPU 而不改模型
- 硬件覆盖 NVIDIA CUDA（默认）、Apple Silicon（实验）、Intel GPU（XPU）

## 适用场景

- 部署级联式语音助手（ASR→LLM→TTS 流式轮次对话）
- 为全双工语音模型提供 /v1/realtime 服务
- 批量或流式生成语音与歌曲（TTS/音乐模型）
- 部署音频转录与说话人分离服务

## 场景标签

`语音 Agent` `语音合成` `语音识别` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L41: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L46: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s
> L65: |**NVIDIA CUDA**|Supported|Default backend with full model coverage.|

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1845 --> 2329
    line [1885, 1907, 1922, 1935, 1942, 1954, 1961, 1966, 1982, 1996, 2003, 2009, 2013, 2016, 2025, 2034, 2044, 2056, 2145, 2175, 2200, 2204, 2234, 2260, 2282, 2289]
```

2026-11-22 1,885 → 2026-12-21 2,289（+404）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a2218cdbdc74` · [字段定义](../../DATASET.md)*
