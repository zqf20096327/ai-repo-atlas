# boris-kz/CogAlg

⭐ 101 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/boris-kz/CogAlg) · [官网](https://boris-kz.github.io/CogAlg/) · 个人维护

**自底向上层级模式发现的计算机视觉实验算法**

作者提出的通用层级模式发现原理的计算机视觉实现草案：从像素开始横向交叉比较，按匹配度聚类，逐层递归形成模式之上的模式，目标函数为模型与环境的对应性。流程由 generative cross-comp、compressive clustering、downward feedback 三阶段构成，无参数训练，反馈仅调节超参数，全程不使用随机化。README 以理论阐述与 ANN/BNN 对比为主，项目公开征集设计与实现贡献，内容采用 CC BY 4.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从像素交叉比较开始的递归层级聚类流程
- 匹配度定义为相对输入压缩（Jaccard 相似度）
- 无直接参数训练，反馈仅调节超参数
- 提供 WIKI 与 CONTRIBUTING 征集贡献，付费报酬

## 适用场景

- 研究自底向上无监督模式发现方法
- 探索图像轮廓与连通性聚类的替代实现思路

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: This is a draft algorithm for primarily bottom-up hierarchical clustering, from pixels to eternity. My objective fun
> L4: Main process is agg_recursion, is designed for consistency with my definition of intelligence: the ability to predic

## 星数曲线

```mermaid
xychart-beta
    title "boris-kz/CogAlg 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 100 --> 102
    line [101, 101]
```

2026-11-06 101 → 2026-12-06 101（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `703ba2363665` · [字段定义](../../DATASET.md)*
