# sgl-project/sglang-omni

⭐ 2,419 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护 · 中文 README

**面向语音/多模态/全双工模型的分布式推理服务运行时**

SGLang-Omni 是一个多阶段模型服务运行时，针对 omni、语音与 TTS 模型的多阶段解码设计：管线拓扑、阶段生命周期、阶段间传输（共享内存/NCCL/NIXL/Mooncake）、模型家族集成层与 OpenAI 兼容服务面，并在适用场景与 SGLang 组合完成自回归调度。服务能力覆盖多模态对话、全双工会话、级联语音助手、TTS/音乐生成、ASR 转写、说话人分离与语音翻译。后端支持 NVIDIA CUDA（默认）、Intel GPU 与实验性 Apple Silicon。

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

- 多阶段运行时：预处理、编码器、自回归引擎、talker、解码器、vocoder 等阶段协同调度
- OpenAI 兼容端点：多模态对话、语音生成、流式语音、转写、realtime 全双工
- 控制面/数据面分离的传输感知执行（共享内存、NCCL、NIXL、Mooncake）
- TTS as a tool 支持用户打断并返回 heard_prefix

## 适用场景

- 部署语音对话助手并支持打断与轮次管理
- 批量或流式提供 TTS 与音乐生成服务
- 提供 ASR 转写与说话人分离 API
- 在 Intel Arc GPU 上端到端服务语音与 omni 模型

## 场景标签

`语音合成` `语音识别` `多模态` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L41: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L46: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s
> L63: |Backend|Status|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1876 --> 2433
    line [1922, 1935, 1942, 1954, 1961, 1966, 1982, 1996, 2003, 2009, 2013, 2016, 2025, 2034, 2044, 2056, 2145, 2175, 2200, 2204, 2234, 2260, 2282, 2289, 2336, 2343, 2387]
```

2026-11-25 1,922 → 2026-12-24 2,387（+465）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1732f5e868a3` · [字段定义](../../DATASET.md)*
