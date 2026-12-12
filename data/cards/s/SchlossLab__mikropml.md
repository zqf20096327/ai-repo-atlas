# SchlossLab/mikropml

⭐ 65 · R · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/SchlossLab/mikropml) · [官网](http://www.schlosslab.org/mikropml) · 组织维护

**给研究者用的 R 监督式机器学习流水线包**

用于分类与回归问题的 R 包，实现 Topçuoğlu 等人 2020 年描述的机器学习流水线，内置数据预处理、超参数调优、交叉验证、测试、模型评估与解释等步骤的默认配置。面向需要构建监督式机器学习模型的用户，尤其是微生物组分类研究者。支持 CRAN、r-universe、GitHub 源码、conda/mamba 多种安装方式，并提供含全部依赖的容器镜像与配套 Snakemake 工作流以便本地或 HPC 上复现运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 run_ml 接口覆盖预处理、调参、交叉验证、评估与解释
- 提供含全部依赖的容器镜像（docker/podman/singularity 均可拉取）
- 配套 Snakemake 工作流，支持本地与 HPC 运行以提升可复现性与扩展性
- 源自微生物组分类研究，方法适用于其他领域

## 适用场景

- 对微生物组数据做分类建模
- 为分类/回归任务快速搭建带默认参数的机器学习流水线
- 在 HPC 上用 Snakemake 工作流批量复现机器学习分析

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L16: An interface to build machine learning models for classification and
> L17: regression problems. `mikropml` implements the ML pipeline described by
> L20: tuning, cross-validation, testing, model evaluation, and interpretation

## 星数曲线

```mermaid
xychart-beta
    title "SchlossLab/mikropml 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 64 --> 66
    line [65, 65]
```

2026-11-13 65 → 2026-12-12 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `eadb5ba58f28` · [字段定义](../../DATASET.md)*
