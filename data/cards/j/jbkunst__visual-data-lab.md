# jbkunst/visual-data-lab

⭐ 56 · HTML · 推送 2026-12-25 · [GitHub](https://github.com/jbkunst/visual-data-lab) · [官网](https://jkunst.com/visual-data-lab/) · 个人维护

**统计与机器学习交互式实验画廊，供学习者可视化理解模型**

一组基于 R/Shiny 构建的交互式实验应用，用于观察统计模型与机器学习算法的行为，如移动数据点、更换决策树、调整聚类数量并实时查看结果。仓库提供统一的应用模板与 DESCRIPTION 元数据规范，通过 Shinylive 导出或 Posit Connect Cloud 部署到 GitHub Pages 画廊；附带主题包 vdltheme（Bootstrap、IBM Plex Sans 字体、Highcharts），并提供 base R 编写的构建检查脚本在 GitHub Actions 中验证应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式调整参数并实时观察模型/聚类结果变化
- Shinylive 默认导出，依赖池共享缓存包，可纯浏览器运行
- 统一应用模板、元数据规范与构建检查脚本
- 部署双路径：Shinylive 或 Posit Connect Cloud

## 适用场景

- 交互式学习 k-means 聚类、决策树等算法原理
- 模拟 ARMA 时间序列并观察自相关模式
- 教学场景中展示欠拟合/过拟合等现象

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: I build these Shiny experiments to understand how statistical models and machine learning algorithms work. Try movin
> L51: **Shinylive** is the default. Choose a dependency pool to share cached packages. The build generates `live/<pool>/<

## 星数曲线

```mermaid
xychart-beta
    title "jbkunst/visual-data-lab 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-27 56 → 2026-12-26 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e6188417762c` · [字段定义](../../DATASET.md)*
