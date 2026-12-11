# sgl-project/sglang-omni

⭐ 2,034 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护

**多阶段多模态与语音模型服务运行时，面向部署者**

面向 omni、语音与 TTS 模型的多阶段服务运行时：将生成过程建模为预处理、编码器、自回归引擎、talker、解码器、声码器等协调阶段，由各阶段专属调度器驱动，控制面协调请求、数据面经共享内存、NCCL、NIXL、Mooncake 传输张量，并对外提供 OpenAI 兼容端点（多模态聊天、语音生成、转录、实时全双工）。与 SGLang 组合完成自回归调度与模型执行。支持 CUDA（默认）、Apple Silicon（实验性）与 Intel XPU 后端，PyPI 安装。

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

- 多阶段运行时：阶段拓扑、生命周期与阶段间传输由运行时管理
- OpenAI 兼容端点覆盖多模态聊天、TTS、ASR 转录与 /v1/realtime 全双工
- 支持级联语音助手：ASR→LLM→TTS 组合，含 VAD、打断与轮次管理
- 三种硬件后端：CUDA 默认、Apple Silicon 实验性、Intel XPU 支持

## 适用场景

- 部署 TTS/ASR/全双工语音模型的推理服务
- 组合 ASR、LLM、TTS 搭建流式语音助手
- 在 Intel Arc GPU 上运行多模态与语音模型服务

## 场景标签

`语音 Agent` `语音合成` `语音识别` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L38: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L43: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s
> L62: |**NVIDIA CUDA**|Supported|Default backend with full model coverage.|

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1745 --> 2060
    line [1771, 1778, 1785, 1794, 1803, 1816, 1826, 1838, 1869, 1885, 1907, 1922, 1935, 1942, 1954, 1961, 1966, 1982, 1996, 2003, 2009, 2013, 2016, 2025, 2034, 2034]
```

2026-11-12 1,771 → 2026-12-11 2,034（+263）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `de5cbfe3be42` · [字段定义](../../DATASET.md)*
