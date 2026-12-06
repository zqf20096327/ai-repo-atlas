# materialyzeai/matpes

⭐ 62 · Python · BSD-3-Clause · 推送 2026-11-30 · [GitHub](https://github.com/materialyzeai/matpes) · [官网](http://matpes.ai) · 组织维护

**面向材料机器学习势训练的基础势能面数据集**

MatPES 是由 Materialyze.AI 实验室与 Materials Project 联合发布的材料势能面数据集，覆盖近乎完整的元素周期表，用于训练机器学习原子间势（MLIP）。数据由静态 DFT 计算生成，包含 PBE 与 r2SCAN 两种泛函结果，最新版本约 40 万结构并提供 train/validation/test 划分。通过 Hugging Face datasets 或 pip 安装的 matpes 包下载，支持 Parquet 与 JSONL 两种格式，并提供转换到 ASE/MatGL/LMDB 的工具及基于 M3GNet/CHGNet/TensorNet 架构的预训练模型。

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

- ~40 万结构的势能面数据，覆盖近乎完整周期表，含 PBE 与 r2SCAN 双泛函数据
- 提供 Hugging Face datasets 下载与 matpes Python 包（pip 安装）及 CLI
- 2025.3 起采用 Parquet 分布格式，支持按列读取与谓词下推过滤
- 发布基于 M3GNet/CHGNet/TensorNet 架构的 MatPES 训练预训练势（经 MatGL 加载）

## 适用场景

- 训练或微调材料机器学习原子间势模型
- 下载材料 DFT 能量/受力/应力数据做性质计算研究
- 查询材料体系的原子电荷（Bader/DDEC6）等派生数据

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L4: MatPES (Materials Potential Energy Surface) is a potential energy surface dataset with near-complete coverage of the
> L5: periodic table, designed to train foundation potentials (FPs), i.e., machine learning interatomic potentials (MLIPs)
> L40: The MatPES dataset is available on Hugging Face. You can use

## 星数曲线

```mermaid
xychart-beta
    title "materialyzeai/matpes 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-12-02", "2026-12-06"]
    y-axis "stars" 60 --> 63
    line [61, 62, 62]
```

2026-11-06 61 → 2026-12-06 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `83521f48817c` · [字段定义](../../DATASET.md)*
