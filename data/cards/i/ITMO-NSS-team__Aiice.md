# ITMO-NSS-team/Aiice

⭐ 10 · Jupyter Notebook · BSD-3-Clause · 推送 2026-09-22 · [GitHub](https://github.com/ITMO-NSS-team/Aiice) · [官网](https://itmo-nss-team.github.io/Aiice/) · 组织维护

**北极海冰浓度时空预测的标准化基准框架**

AIICE 是一个开源 Python 框架，作为北极海冰浓度时空预测的标准化基准。提供可复现的流水线，用于加载、预处理与评估 OSI-SAF 卫星数据，支持短期与长期预测时间跨度。其 AIICE 类提供统一接口，用于加载北极冰数据、准备数据集以及对 PyTorch 模型进行基准评测。通过 pip 安装，原始数据集另可通过 Hugging Face 独立获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标准化基准：对 PyTorch 预测模型做统一评测
- 可复现流水线覆盖卫星数据加载、预处理与评估
- 支持短期与长期预测时间跨度
- 数据集可经 Hugging Face 独立访问

## 适用场景

- 对多种海冰浓度预测模型进行统一基准比较
- 加载并预处理 OSI-SAF 卫星数据用于时空预测实验
- 复现他人报告的海冰预测评测结果

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L8: **AIICE** is an open-source Python framework designed as a standardized benchmark for spatio-temporal forecasting of
> L19: The AIICE class provides a simple interface for loading Arctic ice data, preparing datasets, and benchmarking PyTor

## 星数曲线

```mermaid
xychart-beta
    title "ITMO-NSS-team/Aiice 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-16", "2026-12-20"]
    y-axis "stars" 9 --> 12
    line [10, 11, 10, 10]
```

2026-12-04 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8531b4b936b6` · [字段定义](../../DATASET.md)*
