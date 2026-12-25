# eltonpan/zeosyn_dataset

⭐ 40 · Jupyter Notebook · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/eltonpan/zeosyn_dataset) · [官网](https://doi.org/10.1021/acscentsci.3c01615) · 组织维护

**面向科研人员的沸石合成数据集，支持机器学习分析水热参数**

ACS Central Science 2024 论文的官方仓库，发布包含 23,961 条沸石合成路线、233 种骨架拓扑、921 种有机结构导向剂（OSDA）的合成数据集，每条路线涵盖凝胶组成、反应条件、OSDA SMILES 与产物 IZA 代码。仓库提供 Jupyter notebook 复现论文中的可视化、分类器训练与 SHAP 分析，也可通过 Colab 在线运行；数据以 xlsx/csv 形式存放于 datasets/ 目录。安装依赖 conda 环境，已在 Linux + Python 3.8.8 下测试，非 Linux 系统安装尚未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23,961 条沸石合成路线、233 种拓扑、921 种 OSDA
- SHAP 分析揭示骨架/结构单元关键合成参数
- 提供 Colab 演示 notebook（<3 分钟入门）与预计算 SHAP 值下载
- datasets/ 内含完整数据与 OSDA、沸石描述符文件

## 适用场景

- 复现论文中的可视化、分类器与 SHAP 分析
- 基于合成参数做沸石骨架分类的机器学习研究
- 检索沸石合成路线与 OSDA 描述符数据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L19: **ZeoSyn** is a large **zeolite synthesis dataset** comprising **23,961 zeolite synthesis routes**, 233 zeolite top
> L5: **ZeoSyn: A Comprehensive Zeolite Synthesis Dataset Enabling Machine-learning Rationalization of Hydrothermal Parame

## 星数曲线

```mermaid
xychart-beta
    title "eltonpan/zeosyn_dataset 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-12-19 40 → 2026-12-25 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4cc475d1f37d` · [字段定义](../../DATASET.md)*
