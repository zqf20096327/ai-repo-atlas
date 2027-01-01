# voidful/llm-codec

⭐ 23 · Python · 推送 2026-12-30 · [GitHub](https://github.com/voidful/llm-codec) · [官网](http://eric-lam.com/llm-codec/) · 个人维护

**面向语音 LM 研究者的编解码器训练框架：让 codec token 更易被 LLM 预测**

以 AUV 为基础编解码器、Qwen3-4B-Instruct 为冻结 LM 主干的训练管线：在保持编解码器部署架构不变的前提下，加入 FTP（Medusa 式多头预测未来 audio token）与语义对齐（cosine+对比损失）两类 LM 面向损失，并用可微 Gumbel-Softmax 桥保持离散 token 梯度回传；重建侧保留 mel/STFT/VQ/GAN 等损失。仓库仅含训练与 checkpoint 导出（extract_upload.py 推送至 Hugging Face Hub），TTS 与 SALMon 评测脚本未包含。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FTP 头从冻结 LLM 隐状态预测多个未来 audio token
- SA 用 cosine 与对比损失对齐语音/文本表示
- 部署时无需辅助训练头，推理成本不变
- 25k 步训练脚本与 checkpoint 导出/上传脚本

## 适用场景

- 为语音语言模型训练 LM 友好的离散 audio token
- 复现论文中 token 可学习性与重建质量实验
- 导出训练后 codec 权重并发布到 Hugging Face Hub

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: LLM-Codec is a training framework for adapting a neural audio codec so its
> L13: This repository currently contains the codec training and checkpoint export
> L48: Training uses AUV as the base codec and Qwen3-4B-Instruct as the frozen LM

## 星数曲线

```mermaid
xychart-beta
    title "voidful/llm-codec 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-03 23 → 2027-01-01 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3b163909754b` · [字段定义](../../DATASET.md)*
