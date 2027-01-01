# HojoAI/Hojo-ASR

⭐ 439 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/HojoAI/Hojo-ASR) · 组织维护 · 中文 README

**面向工业部署的对话语音识别模型，支持中英粤川多语言**

Hojo-ASR-V2 是基于 Qwen3 LLM 解码器的语音识别模型，采用 Encoder-Adapter-LLM 框架，经多阶段模块化训练与强化学习优化，针对噪声环境、非正式发音、口语修正和中英混说等复杂场景。支持普通话、英语、粤语和四川话识别，输出文本规范化并提供标准/干净两种转写模式。通过 PyPI 包 hojo_asr_fa 安装，要求 Linux、Python 3.10+ 与 NVIDIA GPU；提供商业支持服务。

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

- Encoder-Adapter-LLM 架构，Qwen3 解码器驱动
- 支持普通话、英语、粤语、四川话识别
- 标准转写与 Clean mode 两种输出模式
- 在 Open ASR Leaderboard 七数据集上给出 WER 与吞吐数据

## 适用场景

- 嘈杂环境或远场录音的转写
- 中英混说对话内容的语音识别
- 集成到产品中的工业级 ASR 部署

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: Hojo-ASR-V2 is a high-performance conversational speech recognition model powered by the Qwen3 LLM decoder. It adopt
> L9: Optimized with multi-stage modular training and reinforcement learning, the model specializes in complex real-world 

## 星数曲线

```mermaid
xychart-beta
    title "HojoAI/Hojo-ASR 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 434 --> 472
    line [469, 450, 449, 448, 437, 438, 437, 438, 439, 439]
```

2026-12-03 469 → 2027-01-01 439（-30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `20bfbfa7d808` · [字段定义](../../DATASET.md)*
