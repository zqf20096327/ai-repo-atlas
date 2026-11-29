# HojoAI/Hojo-ASR

⭐ 469 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/HojoAI/Hojo-ASR) · 组织维护 · 中文 README

**面向工业部署的 LLM 解码器语音识别模型，支持中英粤川**

Hojo-ASR-V1.5 采用 Encoder-Adapter-LLM 架构，以 Qwen3 解码器驱动的对话语音识别模型，经多阶段模块化训练与强化学习优化，面向噪声环境、口语化表达与中英混说等复杂场景。支持普通话、英语、粤语、四川话识别，提供公开英文基准的 WER 评测表与 Python 推理包。要求 Linux 与 NVIDIA Ampere/Ada/Hopper GPU，Flash Attention 需本地编译。官方提供商业支持与企业许可渠道。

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

- Encoder-Adapter-LLM 架构，基于 Qwen3 解码器
- 支持普通话、英语、粤语、四川话及中英混说识别
- 提供 9 个公开英文数据集的 WER 评测结果
- PyPI 包 pip install 即装，附 Python 推理示例

## 适用场景

- 工业部署场景中的中英混合语音转写
- 噪声环境与口语化语音的识别处理
- 接入商业产品的语音识别集成（官方提供支持）

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: Hojo-ASR-V1.5 is a high-performance conversational speech recognition model powered by the Qwen3 LLM decoder. It ado
> L9: Optimized with multi-stage modular training and reinforcement learning, the model specializes in complex real-world 

## 星数曲线

```mermaid
xychart-beta
    title "HojoAI/Hojo-ASR 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-27", "2026-11-29"]
    y-axis "stars" 455 --> 475
    line [474, 473, 456, 470, 471, 470, 469, 469]
```

2026-10-27 474 → 2026-11-29 469（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0128b7083092` · [字段定义](../../DATASET.md)*
