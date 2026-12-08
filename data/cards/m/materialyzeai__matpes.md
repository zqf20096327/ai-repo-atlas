# materialyzeai/matpes

⭐ 62 · Python · BSD-3-Clause · 推送 2026-11-30 · [GitHub](https://github.com/materialyzeai/matpes) · [官网](http://matpes.ai) · 组织维护

**为训练机器学习原子间势提供材料势能面数据集**

MatPES 是由 Materialyze.AI 实验室与 Materials Project 发起的势能面（PES）数据集，覆盖近乎完整的元素周期表，用于训练基础势（机器学习原子间势）。数据由 PBE 与 r2SCAN 两种 DFT 泛函计算，通过 DIRECT 分层采样自 MD 构型。当前版本 2025.3（约 40 万结构，含 Bader/DDEC6 电荷），以 Parquet 为主分发格式并保留 JSONL 旧版。提供 matpes Python 包（pip 安装）下载数据、转换格式及构建 MongoDB 库，并在 MatGL 中发布基于 M3GNet/CHGNet/TensorNet 架构的预训练模型，附 Jupyter 教程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖近乎完整周期表的 DFT 势能面数据集（PBE 与 r2SCAN 双泛函）
- Parquet 列式分发（zstd 压缩，体积约为 JSONL 的 1/4）并支持版本固定（git tag/revision）
- matpes Python 包提供下载、格式转换（ASE/MatGL/LMDB，可选依赖）与 MongoDB 建库工具
- 发布基于 M3GNet/CHGNet/TensorNet 架构的 MatPES 预训练基础势，可配合 MatCalc 计算材料性质

## 适用场景

- 下载 PBE/r2SCAN 势能面数据用于训练机器学习原子间势
- 对已训练的基础势模型做微调（提供教程 notebook）
- 用预训练势快速计算材料弹性等性质
- 将数据导入自有 MongoDB 进行大规模查询分析

## 场景标签

`教程课程` `微调` · 领域:学习与行业

## 证据(README 行号)

> L4: MatPES (Materials Potential Energy Surface) is a potential energy surface dataset with near-complete coverage of the
> L5: periodic table, designed to train foundation potentials (FPs), i.e., machine learning interatomic potentials (MLIPs)
> L39: The MatPES dataset is available on Hugging Face. You can use

## 星数曲线

```mermaid
xychart-beta
    title "materialyzeai/matpes 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-02", "2026-12-08"]
    y-axis "stars" 60 --> 63
    line [61, 62, 62]
```

2026-11-08 61 → 2026-12-08 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `298a53ccc03b` · [字段定义](../../DATASET.md)*
