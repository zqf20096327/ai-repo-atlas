# biasvariancelabs/aitlas

⭐ 233 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/biasvariancelabs/aitlas) · [官网](https://aitlas.readthedocs.io/) · 组织维护

**面向地球观测专家的卫星影像 AI 分析工具箱**

AiTLAS 是面向地球观测（EO）领域的机器学习工具箱，提供卫星影像的分类、语义分割、目标检测、变化检测等探索性与预测性分析能力，并附带 AI-ready 的 EO 数据集仓库。2.0 版本加入 16 个遥感基础模型（AnySat、Prithvi、SatMAE、TerraMind 等）及数据-模型适配器，通过 CompositeModel 动态组合骨干、解码器等组件。要求 Python 3.12，通过 PyPI 或源码安装；数据集需用户自行从各来源下载。配套 Benchmark Arena 基准框架与 EO 数据语义目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 16 个遥感基础模型及对应数据-模型适配器
- 覆盖分类、分割、目标检测、变化检测等多种架构
- 配套含 500+ 模型、22 个数据集的基准框架（aitlas-arena）
- 附带 EO 数据集仓库与语义数据目录

## 适用场景

- 土地利用/覆盖分类与作物类型预测
- 对卫星影像做语义分割定位特定目标
- 遥感影像变化检测（如洪水监测）
- 为 EO 任务基准测试多种深度学习模型

## 场景标签

`目标检测` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: The AiTLAS toolbox (Artificial Intelligence Toolbox for Earth Observation) includes state-of-the-art machine learnin
> L11: ### New foundation models & adapters

## 星数曲线

```mermaid
xychart-beta
    title "biasvariancelabs/aitlas 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-30", "2026-12-31"]
    y-axis "stars" 231 --> 235
    line [232, 234, 233, 233]
```

2026-12-02 232 → 2026-12-31 233（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c950f104732d` · [字段定义](../../DATASET.md)*
