# HojoAI/Hojo-ASR

⭐ 469 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/HojoAI/Hojo-ASR) · 组织维护

**给开发者提供基于 LLM 解码器的语音识别模型**

Hojo-ASR-V1.5 是基于 Qwen3 LLM 解码器的对话语音识别模型，采用 Encoder-Adapter-LLM 框架，经多阶段模块化训练与强化学习优化，面向嘈杂环境、非正式发音、口头更正与中英混说等场景，支持普通话、英语、粤语、四川话识别。通过 PyPI 包安装使用，需 Linux 与 NVIDIA Ampere/Ada/Hopper GPU，提供公开数据集 WER 基准，另提供商业支持服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Encoder-Adapter-LLM 架构，使用 Qwen3 解码器
- 支持普通话、英语、粤语、四川话及中英混说
- 提供公开数据集 WER 基准评测结果
- Apache 2.0 开源，允许学术与商业二次开发

## 适用场景

- 为工业部署场景转录对话语音
- 处理含噪声、口语更正的音频识别
- 中英文混合语音的转写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: Hojo-ASR-V1.5 is a high-performance conversational speech recognition model powered by the Qwen3 LLM decoder. It ado
> L9: Optimized with multi-stage modular training and reinforcement learning, the model specializes in complex real-world 
> L17: The easiest way to use Hojo-ASR is to install the `hojo_asr_fa` Python package from PyPI.

## 星数曲线

```mermaid
xychart-beta
    title "HojoAI/Hojo-ASR 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-27", "2026-12-05"]
    y-axis "stars" 455 --> 474
    line [473, 456, 470, 471, 470, 469, 469]
```

2026-11-02 473 → 2026-12-05 469（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `727799ff5827` · [字段定义](../../DATASET.md)*
