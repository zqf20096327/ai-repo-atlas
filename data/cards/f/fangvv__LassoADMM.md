# fangvv/LassoADMM

⭐ 65 · MATLAB · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/fangvv/LassoADMM) · [官网](https://fangvv.github.io/LassoADMM/) · 组织维护 · 中文 README

**边缘计算下分布式 Lasso 回归的论文源码（MATLAB）**

论文《A Distributed ADMM Approach for Collaborative Regression Learning in Edge Computing》的源代码仓库：基于 ADMM 将 lasso 回归问题分解为多个子问题，由各 IoT 设备用本地数据求解，仅向边缘服务器提供中间结果，训练样本保留在源设备上，用于分布式协同回归学习。软件需求为 Matlab；README 列出论文使用的两个公开数据集并附引用条目。该工作获 ICAIS 2019 会议 Best Paper Award。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ADMM 分解 lasso 回归为可分布式求解的子问题
- 训练样本保留在源设备，设备仅上传中间结果
- 基于两个公开数据集的实验
- 提供完整论文引用信息（CMC 2019）

## 适用场景

- 复现论文中边缘计算场景的分布式 lasso 回归实验
- 研究联邦/分布式学习在 IoT 数据上的回归方法
- 以论文为基础开展边缘协同学习相关研究

## 场景标签

`模型训练` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: This is the source code for our paper: **A Distributed ADMM Approach for Collaborative Regression Learning in Edge C
> L9: > With the recent proliferation of Internet-of-Things (IoT), enormous amount of data are produced by wireless sensor
> L17: Matlab

## 星数曲线

```mermaid
xychart-beta
    title "fangvv/LassoADMM 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 64 --> 66
    line [65, 65]
```

2026-12-04 65 → 2027-01-02 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `685cf2bef1d9` · [字段定义](../../DATASET.md)*
