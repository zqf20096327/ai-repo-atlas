# sgl-project/sglang-omni

⭐ 2,013 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护

**为语音与全模态模型提供的多阶段高性能推理服务运行时**

面向 omni、语音与 TTS 模型的多阶段服务运行时：将生成过程拆分为预处理、编码器、自回归引擎、talker、解码器、vocoder 等阶段，由各阶段专属调度器协同，控制面与中继数据面通过共享内存、NCCL、NIXL、Mooncake 传输张量。对外提供 OpenAI 兼容端点（多模态聊天、语音生成、转录、实时全双工对话等），并在自回归调度与模型执行上与 SGLang 组合。硬件支持 NVIDIA CUDA（默认）、Apple Silicon（实验性）与 Intel XPU。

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

- 多阶段运行时：以可组合阶段建模生成流水线并管理阶段生命周期
- OpenAI 兼容端点覆盖多模态聊天、TTS、ASR 转录、说话人分离与实时全双工对话
- 传输感知执行：共享内存、NCCL、NIXL、Mooncake 多后端
- 支持 CUDA（默认）、Apple Silicon（实验性）与 Intel Arc XPU 后端

## 适用场景

- 部署 Qwen3-Omni、Higgs Audio v3 等语音与全模态模型的推理服务
- 搭建 ASR→LLM→TTS 的流式级联语音助手
- 为应用提供 OpenAI 兼容的语音生成与音频转录接口
- 在 Intel Arc 或 Apple Silicon 上运行语音模型推理

## 场景标签

`推理引擎` `语音识别` `语音合成` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L38: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L43: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1571 --> 2053
    line [1611, 1716, 1746, 1758, 1771, 1778, 1785, 1794, 1803, 1816, 1826, 1838, 1869, 1885, 1907, 1922, 1935, 1942, 1954, 1961, 1966, 1982, 1996, 2003, 2009, 2013]
```

2026-11-06 1,611 → 2026-12-06 2,013（+402）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `531c74e86c85` · [字段定义](../../DATASET.md)*
