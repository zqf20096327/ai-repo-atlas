# janlu89/ncm-12gb

⭐ 3 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/janlu89/ncm-12gb) · 个人维护

**在单张 12GB 消费级 GPU 上复现训练 Next-Concept Model 的研究笔记**

一项在 RTX 3080 Ti (12 GB) 上训练 NCM（VQ-VAE 分层离散码 tokenizer + 分层生成器，由粗到细生成文本）的研究笔记，覆盖 TinyStories 及混合数据集上的小预算训练。以 v0.1–v0.3 版本记录所有实验、运行日志与评估（Gen. PPL 指标），预先注册判定规则并披露偏差与未成功的干预。作者已发布论文 PDF 与 Zenodo DOI，附 REPRODUCING.md 固定 checkpoint 版本；上游 NCM 作者未发布训练代码，故训练配方为带文档记录的重建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- VQ-VAE tokenizer + 分层生成器的完整小预算训练流程
- v0.1–v0.3 全部运行、日志与评估结果随仓库发布
- 预注册判定规则并披露偏差与失败干预的可复现报告
- 固定官方 checkpoint revision 与文件哈希以便复现

## 适用场景

- 在单张 12GB 消费级 GPU 上复现 NCM 训练实验
- 参考小预算下 tokenizer/生成器调优的实证结论
- 查阅分层离散码文本生成的训练配方与评估流程

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L26: **How far can a Next-Concept Model get on one consumer GPU?** This study trains the tokenizer and generator on Tiny
> L62: Next-Concept Models generate text from coarse to fine. A VQ-VAE tokenizer compresses a story into a hierarchy of di
> L58: > **Scope:** a study of training at small budgets on an RTX 3080 Ti (12 GB), not a full reproduction of the NCM pap

## 星数曲线

```mermaid
xychart-beta
    title "janlu89/ncm-12gb 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `875f9bca967b` · [字段定义](../../DATASET.md)*
