# frjnn/bhtsne

⭐ 95 · Rust · MIT · 推送 2026-11-16 · [GitHub](https://github.com/frjnn/bhtsne) · [官网](https://docs.rs/bhtsne) · 个人维护

**Rust 实现的并行 t-SNE 降维库，支持 Barnes-Hut 与精确路径**

以 Rust crate 形式发布的 t-SNE 实现，提供并行 Barnes-Hut 加速路径与精确路径，通过 Cargo.toml 依赖引入使用；支持自定义数据类型与自定义距离度量（如字符串距离），嵌入维度 D 支持 2-7（Barnes-Hut 路径，基于 Z-order 编码）或任意 D（精确路径）；另提供 FFT 加速的 FIt-SNE 路径处理较大数据集，每轮代价随点数近乎平坦。基于 rayon 自动并行，线程数等于可用 CPU 数。嵌入维度受各路径限制。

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

- 并行 Barnes-Hut 与 exact 两条 t-SNE 路径，支持自定义数据类型与距离度量
- FIt-SNE：FFT 加速插值路径，每轮代价 O(n)，适用于较大数据集
- 基于 rayon 自动按 CPU 核数并行
- 底层 Morton 线性树以独立 crate barnes-hut-tree 发布，可复用于其他力近似问题

## 适用场景

- 对高维向量数据做 2-7 维嵌入可视化
- 较大数据集上用 FIt-SNE 路径加速降维
- 在 Rust 数据科学流程中嵌入 t-SNE 步骤

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L9: Parallel Barnes-Hut and exact implementations of the t-SNE algorithm written in Rust. The tree-accelerated version o
> L25: The implementation supports custom data types and custom defined metrics. For instance, general vector data can be 

## 星数曲线

```mermaid
xychart-beta
    title "frjnn/bhtsne 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 94 --> 96
    line [95, 95]
```

2026-11-07 95 → 2026-12-07 95（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `985604c8a5bc` · [字段定义](../../DATASET.md)*
