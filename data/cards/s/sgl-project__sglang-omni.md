# sgl-project/sglang-omni

⭐ 2,282 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护

**面向全模态/语音/TTS 模型的多阶段服务运行时**

SGLang-Omni 是一个多阶段模型服务运行时，服务对象为 omni、语音与 TTS 模型。它将生成过程建模为协调的多个阶段（预处理、编码器、自回归引擎、talker、解码器、vocoder 等），为各阶段提供专用调度，通过控制面与数据面在共享内存、NCCL、NIXL、Mooncake 后端间传输张量，并暴露 OpenAI 兼容端点（多模态聊天、语音生成、转录等）。自回归调度与模型执行在适用场景下与 SGLang 组合完成。面向部署与推理系统的开发者与生产环境。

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

- 多阶段运行时：建模为预处理/编码器/自回归引擎/talker/解码器/vocoder 等协调阶段
- Stage–Process–GPU（SPG）拓扑可在不改模型的情况下分组阶段并放置到 GPU
- OpenAI 兼容 API：多模态聊天、语音生成、流式语音、转录、全双工 /v1/realtime
- 支持级联语音助手（ASR→LLM→TTS）与全双 duplex 对话模型

## 适用场景

- 部署 TTS/ASR/全模态模型并提供 OpenAI 兼容 API
- 构建支持打断与轮次管理的流式语音助手
- 多说话人语音合成、歌词生成歌曲与语音翻译服务

## 场景标签

`推理引擎` `语音合成` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L41: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L46: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1828 --> 2323
    line [1869, 1885, 1907, 1922, 1935, 1942, 1954, 1961, 1966, 1982, 1996, 2003, 2009, 2013, 2016, 2025, 2034, 2044, 2056, 2145, 2175, 2200, 2204, 2234, 2260, 2282]
```

2026-11-21 1,869 → 2026-12-20 2,282（+413）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d8565bc3622c` · [字段定义](../../DATASET.md)*
