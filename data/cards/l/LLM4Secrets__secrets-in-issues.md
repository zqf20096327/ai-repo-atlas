# LLM4Secrets/secrets-in-issues

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-12-03 · [GitHub](https://github.com/LLM4Secrets/secrets-in-issues) · [官网](https://dl.acm.org/doi/10.1145/3793302.3793348) · 组织维护

**LLM 检测 GitHub issue 中泄露密钥的论文复现包**

MSR 2026 论文《Secret Leak Detection in Software Issue Reports using LLMs》的复现包：提供两阶段检测管线（正则抽取候选字符串 + LLM 上下文分类判定真伪）、54,148 条实例的基准数据集（5,881 条人工核验真密钥）及爬取/分析脚本。复现路径为 Jupyter notebook 与 Python 脚本，覆盖正则+熵基线、特征分类器、TextCNN、CodeBERT 微调及 LLaMA/Qwen/Mistral/Gemma/DeepSeek 微调与 GPT-4o/Gemini 少样本评测。数据与预测结果分存 Zenodo 与 Google Drive，仓库本身不含。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段管线：正则抽取 + LLM 分类，54,148 条基准实例（5,881 条人工核验）
- 覆盖基线、经典 ML、深度学习与 LLM（微调/少样本）多类方法的复现 notebook
- 178 个真实仓库的 in-the-wild 测试集（test_wild.csv）
- 附 GitHub issue 爬取与数据趋势分析/可视化脚本

## 适用场景

- 复现论文中密钥检测方法的实验结果
- 在自己研究的密钥泄露检测中复用该数据集
- 评估不同模型在 issue 报告密钥分类上的表现

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L7: This repository contains the replication package for our MSR 2026 paper **"Secret Leak Detection in Software Issue R
> L15: Our pipeline combines regular expression–based extraction with large language model (LLM)–based contextual classifi

## 星数曲线

```mermaid
xychart-beta
    title "LLM4Secrets/secrets-in-issues 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5e7797c0fd5f` · [字段定义](../../DATASET.md)*
