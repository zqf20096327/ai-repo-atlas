# morinim/ultra

⭐ 21 · C++ · MPL-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/morinim/ultra) · [官网](https://ultraevolution.org/) · 个人维护

**给开发者的 C++23 进化算法框架，覆盖分类/符号回归/优化**

ULTRA 是 Vita 项目的完整重写版，以 C++23 静态库形式提供遗传规划、遗传算法与差分进化三类进化算法实现，内置并发支持、数学原语集与详细运行日志，附带 wopr 命令行工具。构建要求为符合 C++23 标准的编译器、CMake 与 Python 3（构建期使用），支持 Linux 与 Windows，macOS/BSD 为尽力支持。文档含官方站教程与 First 60 minutes 入门指南；GitHub wiki 可能包含尚未进入正式发布版的功能说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 遗传规划、遗传算法、差分进化三类算法，支持并发
- 提供 wopr CLI 工具，可直接对 CSV 数据集运行实验
- 最小依赖构建：C++23 编译器 + CMake，可生成单头文件使用
- 提供 Docker 镜像，无需本地 C++23 工具链即可试用

## 适用场景

- 对声呐、鸢尾花等数据集做分类建模
- 拟合目标函数做符号回归
- 求解 Rastrigin 类数学优化与调度问题

## 场景标签

 · 领域:机器学习/进化计算

## 证据(README 行号)

> L20: ULTRA is a scalable, high-performance C++ framework for evolutionary algorithms, covering genetic programming, gene
> L22: It is suitable for [classification][classification], [symbolic regression][sr], content-based image retrieval, data

## 星数曲线

```mermaid
xychart-beta
    title "morinim/ultra 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-25 20 → 2026-12-24 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fb25857cb13c` · [字段定义](../../DATASET.md)*
