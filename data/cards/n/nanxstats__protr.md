# nanxstats/protr

⭐ 53 · R · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/nanxstats/protr) · [官网](https://nanx.me/protr/) · 组织维护

**为蛋白质序列生成数值特征的 R 工具包**

protr 是发布于 CRAN 的 R 包，为蛋白质序列计算多种数值描述符：氨基酸组成、自相关、CTD、联合三联体、序列序、PseAAC、PSSM 谱描述符，以及基于主成分/因子分析/多维缩放/BLOSUM-PAM 矩阵的 PCM 建模描述符；另提供序列两两比对与并行相似度计算、GO 语义相似度，及从 UniProt 取序列、读取 FASTA/PDB 等工具。配套 Shiny 应用 ProtrWeb 提供网页版描述符计算。有对应论文（Xiao et al. 2015, Bioinformatics）供引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供氨基酸组成/CTD/PseAAC/PSSM 等多类蛋白序列描述符
- 支持并行化的成对序列相似度与 GO 语义相似度计算
- 可从 UniProt 检索序列，读取 FASTA/PDB 格式
- 配套 Shiny 网页应用 ProtrWeb

## 适用场景

- 为蛋白序列构建机器学习特征
- 批量计算蛋白序列间的成对相似度
- 通过网页应用计算蛋白序列描述符
- 引用论文作为生物信息学特征提取方法来源

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Comprehensive toolkit for generating various numerical features of protein sequences described in Xiao et al. (2015)
> L46: ## List of supported descriptors

## 星数曲线

```mermaid
xychart-beta
    title "nanxstats/protr 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 52 --> 54
    line [53, 53]
```

2026-12-31 53 → 2027-01-02 53（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `2d4d6c93c430` · [字段定义](../../DATASET.md)*
