# AI4Science-WestlakeU/RealPDEBench

⭐ 146 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/AI4Science-WestlakeU/RealPDEBench) · [官网](https://realpdebench.github.io/) · 组织维护

**科研基准：真实-仿真配对数据的物理系统 ML 评测**

RealPDEBench 提供首个带配对真实测量与匹配数值模拟数据的科学 ML 基准，面向复杂物理系统的时空预测与 sim-to-real 转移研究。包含 5 个场景数据集（cylinder/fsi/foil 等）、700+ 轨迹、10 个基线模型（FNO、DeepONet、Transolver 等）与 9 种评估指标。通过 pip 安装代码库，数据集与预训练检查点托管于 Hugging Face，提供下载器、训练与评估命令行入口。许可为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个数据集场景、700+ 真实-仿真配对轨迹
- 10 个基线模型统一训练/评估流水线与 9 种指标
- 预训练检查点覆盖 10 模型×5 场景×3 训练范式，托管于 Hugging Face
- 内置数据版本管理（v2.0.0–v2.0.2）与模式化下载器

## 适用场景

- 在真实物理数据上评测时空预测模型
- 研究 sim-to-real 迁移与微调范式
- 复现论文 Table 1 结果或参加 RealPDE 竞赛

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L37: RealPDEBench is the first scientific ML benchmark with **paired real-world measurements and matched numerical simul
> L41: - **5 Datasets**: `cylinder`, `fsi`, `controlled_cylinder`, `foil`, `combustion`
> L10: License: CC BY-NC 4.0

## 星数曲线

```mermaid
xychart-beta
    title "AI4Science-WestlakeU/RealPDEBench 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-26", "2027-01-02"]
    y-axis "stars" 142 --> 147
    line [143, 144, 145, 146, 146]
```

2026-12-04 143 → 2027-01-02 146（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4c2d3f0b07dc` · [字段定义](../../DATASET.md)*
