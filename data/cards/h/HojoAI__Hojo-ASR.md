# HojoAI/Hojo-ASR

⭐ 437 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/HojoAI/Hojo-ASR) · 组织维护 · 中文 README

**面向工业部署的对话语音识别模型，基于 LLM 解码器**

Hojo-ASR-V1.5 是采用 Encoder-Adapter-LLM 框架、以 Qwen3 LLM 解码器驱动的对话语音识别模型，经多阶段模块化训练与强化学习优化，针对嘈杂环境、非正式发音、口语纠正及中英混说等复杂真实场景，支持普通话、英语、粤语和四川话识别。通过 PyPI 包提供推理库，要求 Linux、NVIDIA Ampere/Ada/Hopper GPU 与 FFmpeg 共享库；README 提供 WER 评测表、arXiv 技术报告链接及商业化支持渠道。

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

- 支持普通话、英语、粤语、四川话及中英 code-switching 识别
- Encoder-Adapter-LLM 框架，Qwen3 解码器驱动
- 提供公开英文数据集 WER 评测表（LibriSpeech Clean 1.15）
- 提供面向企业集成的商业支持与定制语音开发

## 适用场景

- 为产品集成对话语音转写能力
- 嘈杂环境或口语化场景下的语音识别部署
- 中英混说内容的转写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: Hojo-ASR-V1.5 is a high-performance conversational speech recognition model powered by the Qwen3 LLM decoder. It ado
> L9: Optimized with multi-stage modular training and reinforcement learning, the model specializes in complex real-world 

## 星数曲线

```mermaid
xychart-beta
    title "HojoAI/Hojo-ASR 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 434 --> 473
    line [470, 469, 450, 449, 448, 437, 438, 438]
```

2026-11-25 470 → 2026-12-24 438（-32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c21895b8cddf` · [字段定义](../../DATASET.md)*
