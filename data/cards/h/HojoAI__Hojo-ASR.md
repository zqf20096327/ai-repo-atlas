# HojoAI/Hojo-ASR

⭐ 469 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/HojoAI/Hojo-ASR) · 组织维护

**面向工业部署的对话语音识别模型，支持中英粤语川话**

Hojo-ASR-V1.5 是基于 Qwen3 LLM 解码器的语音识别模型，采用 Encoder-Adapter-LLM 框架，经多阶段模块化训练与强化学习优化，针对嘈杂环境、非正式发音、口语纠错与中英混说等复杂场景。支持普通话、英语、粤语和四川话识别，附公开英文基准的 WER 数据。以 PyPI 包 hojo_asr_fa 提供，需 Linux、NVIDIA Ampere/Ada/Hopper GPU 及 FFmpeg；另有商业支持（集成协助、定制语音开发、企业许可）。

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

- 基于 Qwen3 LLM 解码器的 Encoder-Adapter-LLM 框架
- 支持普通话、英语、粤语、四川话及中英混说
- 经强化学习优化的推理速度，面向工业部署
- PyPI 包安装，提供 Python 用法示例与公开基准 WER

## 适用场景

- 对话语音转录（含嘈杂环境与口语化表达）
- 中英混说场景的语音识别集成
- 需要方言识别的语音输入应用

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: Hojo-ASR-V1.5 is a high-performance conversational speech recognition model powered by the Qwen3 LLM decoder. It ado
> L9: Optimized with multi-stage modular training and reinforcement learning, the model specializes in complex real-world 

## 星数曲线

```mermaid
xychart-beta
    title "HojoAI/Hojo-ASR 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-27", "2026-11-30"]
    y-axis "stars" 455 --> 475
    line [474, 473, 456, 470, 471, 470, 469, 469]
```

2026-10-28 474 → 2026-11-30 469（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `206dbe823580` · [字段定义](../../DATASET.md)*
