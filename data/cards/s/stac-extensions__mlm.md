# stac-extensions/mlm

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/stac-extensions/mlm) · [官网](https://stac-extensions.github.io/mlm/) · 组织维护

**为遥感 ML 模型提供 STAC 标准元数据扩展规范**

STAC 的机器学习模型（MLM）扩展规范，定义一组标准字段用于描述基于航拍/卫星影像训练的 ML 模型：传感器波段、输入输出变换与形状、权重与架构元数据、超参数、训练数据交叉引用、科学文献引用，以及部署推理服务所需的运行时环境（加速器类型、显存占用、框架版本）。字段可用于 STAC Collection、Item 与 Asset，使模型可随数据集一同被检索与复用。规范偏监督学习，相关字段可选。配套提供 Pydantic 实现包 stac-model 与 pystac 官方集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定义模型名称、架构、任务、框架版本等标准元数据字段
- 描述推理运行时需求：加速器类型、数量、显存占用与 batch size 建议
- 记录权重、代码、超参数与训练数据集交叉引用及论文引用
- 提供 stac-model（Pydantic）与 pystac v1.13.0+ 官方扩展集成

## 适用场景

- 为遥感模型构建可检索的 STAC 模型目录
- 记录部署推理服务所需的运行环境与硬件要求
- 为已发表模型补充论文引用与训练数据出处

## 场景标签

 · 领域:地理空间/数据标准

## 证据(README 行号)

> L20: The STAC Machine Learning Model (MLM) extension provides a standard set of fields to describe machine learning mode
> L34: 4. Flexible description of the runtime environment to be able to run the model
> L44: > Francis Charette-Migneault, Ryan Avery, Brian Pondi, Joses Omojola, Simone Vaccari, Parham Membari, Devis Peressu

## 星数曲线

```mermaid
xychart-beta
    title "stac-extensions/mlm 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-26", "2026-12-10", "2026-12-11"]
    y-axis "stars" 70 --> 74
    line [71, 72, 73, 72, 72]
```

2026-11-12 71 → 2026-12-11 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `8b2b6de6eea5` · [字段定义](../../DATASET.md)*
