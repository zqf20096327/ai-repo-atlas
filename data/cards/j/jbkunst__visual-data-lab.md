# jbkunst/visual-data-lab

⭐ 56 · HTML · 推送 2026-12-02 · [GitHub](https://github.com/jbkunst/visual-data-lab) · [官网](https://jkunst.com/visual-data-lab/) · 个人维护

**数据、统计与机器学习交互式教学实验画廊**

个人维护的交互式实验集合：每个顶层文件夹是一个 Shiny 应用，通过 Shinylive（WebAssembly 运行时）在浏览器中运行，无需本地安装 R。仓库定义了应用模板、DESCRIPTION 元数据规范、依赖池机制（同池应用共享运行时以改善冷启动）、GitHub Actions 构建画廊站点，以及 Posit Connect Cloud 服务器部署路径。README 主要面向应用贡献者，规定了主题包 vdltheme 的 WebAssembly 发布流程、视觉风格与文案长度限制。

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

- Shinylive/WebAssembly 运行时使应用在浏览器中直接运行
- 依赖池机制按依赖栈分组以改善冷启动性能
- GitHub Actions 自动构建画廊与 Shinylive 导出
- 共享主题包 vdltheme 提供 WebAssembly 标签发布流程

## 适用场景

- 在浏览器中交互探索 kmeans 聚类、过拟合欠拟合等概念
- 按仓库模板新增一个教学用 Shiny 应用
- 搭建按依赖池组织的教学应用画廊站点

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Interactive experiments in data, statistics, machine learning, and visualization.
> L7: Visual Data Lab is a personal space to build interactive experiments around data, statistics and machine learning. I
> L40: Shinylive is the default runtime. It does not need to be declared explicitly.

## 星数曲线

```mermaid
xychart-beta
    title "jbkunst/visual-data-lab 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-04"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-01 56 → 2026-12-04 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0394ba15766e` · [字段定义](../../DATASET.md)*
