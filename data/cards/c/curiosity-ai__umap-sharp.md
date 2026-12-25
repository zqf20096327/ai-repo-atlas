# curiosity-ai/umap-sharp

⭐ 51 · C# · MIT · 推送 2026-12-14 · [GitHub](https://github.com/curiosity-ai/umap-sharp) · 个人维护

**UMAP 降维的 C# 库：将高维向量投影为 2/3 维以可视化聚类**

UMAP 算法的 C# 重新实现，源自 JavaScript 版本、其基础为 Python 版本。对输入的向量数组执行非线性降维：InitializeFit 接收等长向量数组并返回建议迭代轮数，逐轮调用 Step 后从 GetEmbedding 取得降维结果，输出顺序与输入一致。支持自定义距离函数（含余弦及归一化向量变体）、邻居数、进度回调等构造参数，并参照 fastText 的方式实现无锁多线程优化。附带 HDBSCAN 聚类（kd-tree 实现，O(n·k·log n)）与 MNIST 10x10 可视化的完整示例。通过 NuGet 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UMAP 降维：InitializeFit/Step/GetEmbedding 的迭代式 API
- 可配置距离函数、邻居数、维度、自定义 epoch 与进度回调
- 参照 fastText 的无锁多线程优化，可禁用多线程
- 内置 HDBSCAN 对投影结果聚类，无需指定簇数

## 适用场景

- 把文档/实体嵌入向量降到 2-3 维做散点图与聚类探索
- 对投影结果用 HDBSCAN 自动划分稠密簇
- 运行 MNIST 类数据的二维/三维可视化示例

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: This is a C# reimplementation of the JavaScript version, which was based upon the Python version.
> L7: "Uniform Manifold Approximation and Projection (UMAP) is a dimension reduction technique that can be used for visual

## 星数曲线

```mermaid
xychart-beta
    title "curiosity-ai/umap-sharp 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-26 51 → 2026-12-25 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e09e70137e8e` · [字段定义](../../DATASET.md)*
