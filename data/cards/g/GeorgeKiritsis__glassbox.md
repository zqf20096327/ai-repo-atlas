# GeorgeKiritsis/glassbox

⭐ 4 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/GeorgeKiritsis/glassbox) · [官网](https://georgekiritsis.github.io/glassbox/) · 个人维护

**Claude Code 技能：以真实计算逐步演示算法/ML/体系结构**

一个 Claude Code 技能包：让 Claude 为计算机科学概念编写确定性的模型模块，先用梯度检查、参照实现、确定性测试等手段校验，再据此生成可逐步播放、回退、拖动进度条的单文件 HTML 动图，图中数字与计算轨迹一致。内置 11 个示例，覆盖 Dijkstra、快速排序、反向传播、k-means、注意力机制、缓存与流水线等。仅需 Node 20.10+，无 API key、无 npm 依赖；UI 校验需 Chrome/Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个图中的数字来自真实计算并经 --check 校验后才绘制
- 6 步流水线：建模→分相→校验→渲染→讲解→无头浏览器 UI 验证
- 11 个内置示例覆盖算法、机器学习与计算机架构三类主题
- 无外部依赖：仅用 Node 内置模块，无需 API key

## 适用场景

- 教学中逐步展示 Dijkstra、反向传播等算法的真实运行过程
- 为 ML 课程生成梯度检查通过的损失曲线与决策边界演示
- 演示缓存命中率、流水线冒险等体系结构概念

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  A Claude Code skill that explains a computer science idea by running it. Step-through figures for algorithms, machi
> L45: 1. **Model.** Claude writes `model.mjs`: the data and the algorithm as a pure, seeded ES module that returns the wh
> L52: The result is one standalone HTML file with three tabs (the animation, an About page, and the checks that passed), 

## 星数曲线

```mermaid
xychart-beta
    title "GeorgeKiritsis/glassbox 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `79fd621749b3` · [字段定义](../../DATASET.md)*
