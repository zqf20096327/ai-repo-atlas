# jbkunst/visual-data-lab

⭐ 56 · HTML · 推送 2026-12-25 · [GitHub](https://github.com/jbkunst/visual-data-lab) · [官网](https://jkunst.com/visual-data-lab/) · 个人维护

**统计与机器学习交互式 Shiny 教学实验画廊**

由作者用 R Shiny 构建的交互式实验集合，用于理解统计模型与机器学习算法的运行方式，例如移动数据点、更换决策树、调整聚类数量并观察结果变化。每个实验是一个独立 app，通过 DESCRIPTION 元数据纳入 Quarto 画廊，默认以 Shinylive（WebAssembly）在 GitHub Pages 上发布，也可部署到 Posit Connect Cloud。仓库提供 run_app 本地运行助手、vdltheme 主题包、截图生成与构建检查脚本（check_apps.R），并约定了新增实验的目录与文案规范。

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

- 交互式 Shiny 实验：移动数据点、更换树模型、调整聚类数并实时观察
- Shinylive（webR/WebAssembly）默认发布到 GitHub Pages，支持共享依赖池
- run_app 本地助手无需克隆仓库即可下载并运行单个 app
- 提供 DESCRIPTION 元数据规范、截图流水线与 base R 构建检查脚本

## 适用场景

- 我想直观理解 k-means、时间序列 ARMA、欠拟合/过拟合等概念
- 教学中让学生动手交互式观察模型参数变化的影响
- 参考其工程化流程来组织自己的 Shiny 教学画廊

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: I build these Shiny experiments to understand how statistical models and machine learning algorithms work. Try movin
> L51: **Shinylive** is the default. Choose a dependency pool to share cached packages. The build generates `live/<pool>/<
> L100: Run `Rscript --vanilla R/check_apps.R` from the root. This is the first check after checkout and R setup in the Pa

## 星数曲线

```mermaid
xychart-beta
    title "jbkunst/visual-data-lab 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-12-02 56 → 2027-01-01 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `47c304b775d0` · [字段定义](../../DATASET.md)*
