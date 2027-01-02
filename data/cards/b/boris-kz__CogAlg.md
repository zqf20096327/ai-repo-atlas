# boris-kz/CogAlg

⭐ 101 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/boris-kz/CogAlg) · [官网](https://boris-kz.github.io/CogAlg/) · 个人维护

**自下而上层次模式发现算法的实验性 CV 实现**

作者提出的通用层次模式发现原理的计算机视觉实现草稿：从像素逐级交叉比较（cross-comp）与连通性聚类，逐层形成模式之模式，目标函数为模型-环境对应度的提升。流程分三阶段：生成式比较、压缩式聚类、向下反馈调节超参数；无随机初始化与直接参数训练。README 以理论阐述为主，附 Outline 表说明各层级的比较算子与已知方法（边缘检测、凝聚聚类等）的对应关系。项目自称开放、寻求概念设计方面的协作，内容以 CC BY 4.0 发布。未提供安装或运行说明。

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

- 从像素开始的递归层次交叉比较与聚类流程（agg_recursion）
- 相似度定义为相对压缩（Jaccard），差分阻断投影
- 反馈仅调节超参数，无随机化与反向传播训练
- 与 transformers/CNN/GNN 自注意力的机制对应比较

## 适用场景

- 研究自监督/无监督模式发现算法的原理与实现
- 探索图像轮廓与层次聚类的替代计算路径

## 场景标签

 · 领域:机器学习/计算机视觉

## 证据(README 行号)

> L1: CogAlg
> L3: This is a draft algorithm for primarily bottom-up hierarchical clustering, from pixels to eternity. My objective fun
> L15: The first two stages are broadly similar to self-attention and feed-forward in transformers, but with dual hierarch

## 星数曲线

```mermaid
xychart-beta
    title "boris-kz/CogAlg 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 100 --> 102
    line [101, 101]
```

2026-12-03 101 → 2027-01-02 101（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `103264368655` · [字段定义](../../DATASET.md)*
