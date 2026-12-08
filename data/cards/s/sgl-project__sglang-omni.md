# sgl-project/sglang-omni

⭐ 2,025 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护 · 中文 README

**面向多模态/语音/TTS 模型的多阶段高性能推理服务运行时**

SGLang-Omni 是一个多阶段模型服务运行时，将生成过程建模为预处理、编码器、自回归引擎、talker、vocoder 等协调阶段，负责管线拓扑、阶段生命周期、阶段间传输（共享内存/NCCL/NIXL/Mooncake）与 OpenAI 兼容 API 面，并与 SGLang 组合完成自回归调度与模型执行。服务于 omni 对话、全双工会话、级联语音助手、TTS、ASR、说话人分离、语音翻译、音乐及图像视频生成等场景。默认后端为 NVIDIA CUDA，支持 Intel GPU 与实验性 Apple Silicon。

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

- 多阶段运行时：模型生成拆分为调度器匹配的专用阶段
- OpenAI 兼容端点覆盖多模态对话、语音生成与转录
- 支持共享内存、NCCL、NIXL、Mooncake 等阶段间传输后端
- 硬件覆盖 NVIDIA CUDA、Intel Arc (XPU) 与实验性 Apple Silicon

## 适用场景

- 部署全双工实时语音对话服务
- 搭建 ASR → LLM → TTS 的流式级联语音助手
- 提供 OpenAI 兼容的批量与流式 TTS/ASR 接口
- 部署多说话人 TTS 与音乐生成服务

## 场景标签

`语音 Agent` `语音合成` `语音识别` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L38: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L43: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s
> L62: |**NVIDIA CUDA**|Supported|Default backend with full model coverage.|

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1686 --> 2046
    line [1716, 1746, 1758, 1771, 1778, 1785, 1794, 1803, 1816, 1826, 1838, 1869, 1885, 1907, 1922, 1935, 1942, 1954, 1961, 1966, 1982, 1996, 2003, 2009, 2013, 2016, 2016]
```

2026-11-08 1,716 → 2026-12-08 2,016（+300）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3e90af82543c` · [字段定义](../../DATASET.md)*
