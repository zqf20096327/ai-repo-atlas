# JinhaoLee/WCA

⭐ 19 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/JinhaoLee/WCA) · 组织维护

**给视觉-语言模型提供零样本分类相似度对齐方法（ICML2024）**

ICML 2024 论文的官方实现仓库：提出加权视觉-文本交叉对齐（WCA）方法，通过对输入图像做局部视觉提示（分块编码）、用 LLM 生成的详细文本描述做文本提示，结合块权重与文本权重计算相似度矩阵来细化对齐得分，用于提升预训练视觉-语言模型（如 CLIP）的零样本分类。仓库提供 requirements.txt 依赖管理、cfgs 数据集配置文件与 main.py 推理脚本，MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 局部视觉提示 + 相似度矩阵的 WCA 对齐方法
- 利用 LLM 生成文本描述增强零样本分类
- 提供 requirements.txt、cfgs 配置与 main.py 推理脚本
- MIT 许可，附论文与项目页链接

## 适用场景

- 在自有数据集上复现论文的零样本分类结果
- 研究视觉-语言模型的图像-文本对齐机制
- 基于 CLIP 类模型构建零样本图像分类实验

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L1: Visual-Text Cross Alignment: Refining the Similarity Score in Vision-Language Models (ICML2024)
> L31: Recent research shows that using a pre-trained vision-language model (VLM), like CLIP, to align a query image with 
> L59: The main script of the project is `main.py`. It can be run from the command line using the following command:

## 星数曲线

```mermaid
xychart-beta
    title "JinhaoLee/WCA 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e359fb68762a` · [字段定义](../../DATASET.md)*
