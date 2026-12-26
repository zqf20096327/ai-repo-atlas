# HenryZ838978/RepRAG

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/HenryZ838978/RepRAG) · [官网](https://doi.org/10.5281/zenodo.24672318) · 个人维护 · 中文 README

**为冻结语音模型检索注入隐层修正，降低 ASR 错误率**

RepRAG 将知识库编译为帧级修正向量，按帧检索后注入冻结语音模型中间层，不训练任何参数。以纯文本经多音色 TTS 生成参考音频构建知识包，支持 Qwen3-ASR、Whisper-large-v3 等 7 个模型，README 报告目标语言/方言错误率下降 30–73%。模型权重不变，关闭检索即恢复原始输出。限制：无法补足模型完全缺失的知识，注入强度需按模型调参，知识存储占用较大（约 565 MB/包）。提供 Python 脚本复现与 Hugging Face 验证包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需训练：模型权重不变，加知识即加参考，关闭检索恢复原模型
- 7 个语音模型同一方案，支持 Qwen3-ASR/FireRedASR2/Step-Audio 2/Whisper-large-v3 等
- 纯文本知识经多音色 TTS 转参考音频编译入库
- 反转注入符号误差单调上升，附各模型剂量安全包络分析

## 适用场景

- 让 ASR 模型在不训练的情况下更好地支持特定方言或语言
- 在无配对数据时替代 LoRA 微调，或叠加在已训练模型之上
- 研究隐层表示干预与激活空间检索机制

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: RAG puts **text** in the prompt. RepRAG puts **edits** in the model's hidden states. It compiles a knowledge base i
> L16: - **Seven speech models, one recipe.** Error rates drop by 30–73% on targets the models claim but handle badly. Exa

## 星数曲线

```mermaid
xychart-beta
    title "HenryZ838978/RepRAG 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `955bd1b652c2` · [字段定义](../../DATASET.md)*
