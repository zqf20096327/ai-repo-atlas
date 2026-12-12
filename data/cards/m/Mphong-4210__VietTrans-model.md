# Mphong-4210/VietTrans-model

⭐ 9 · 推送 2026-12-03 · [GitHub](https://github.com/Mphong-4210/VietTrans-model) · [官网](https://www.viettrans.info/) · 个人维护

**黑傣语到越南语的深度学习机器翻译模型项目**

VietTrans 是一个面向低资源语言黑傣语（Tai Dam，泰越文字）到越南语的机器翻译研究项目。基于 Meta AI 的 NLLB-200-distilled-600M，采用 LoRA 参数高效微调，并包含黑傣语-越南语平行语料构建、音节级分词研究、词表扩展、词典式嵌入初始化等贡献，使用 chrF++ 评估翻译质量。模型权重与分词器托管于 Hugging Face，另设项目网站。README 未给出安装与运行步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 NLLB-200-distilled-600M，LoRA 参数高效微调
- 构建黑傣语-越南语平行语料库
- 音节级分词研究与词表扩展、词典式嵌入初始化
- 模型权重与分词器文件发布在 Hugging Face

## 适用场景

- 将黑傣语文本翻译为越南语
- 研究低资源语言的神经机器翻译适配方法
- 复用其平行语料与分词方案开展相关研究

## 场景标签

`微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: VietTrans is a machine translation project aiming to translate Black Tai (Tai Dam) into Vietnamese using Deep Learni
> L7: The project focuses on addressing the challenges of low-resource languages through multilingual neural machine trans

## 星数曲线

```mermaid
xychart-beta
    title "Mphong-4210/VietTrans-model 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 6 --> 10
    line [7, 9, 9]
```

2026-12-06 7 → 2026-12-12 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `36cb38652f04` · [字段定义](../../DATASET.md)*
