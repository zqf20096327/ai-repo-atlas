# dustalov/evalica

⭐ 68 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/dustalov/evalica) · [官网](https://evalica.readthedocs.io/latest/) · 个人维护

**给开发者的成对比较统计评估工具包（Python+Rust）**

Evalica 是一个评估工具包，提供排名、评分者间信度与不确定性估计的统计实现，Rust 核心配 Python API，兼容 NumPy 数组与 pandas 数据框。实现 Bradley–Terry、Elo、PageRank、Krippendorff's alpha 等多种方法，附 CLI 用于脚本与原型，内置可启动的 Gradio Web 应用。支持 pip/conda 安装，Rust 侧可通过 cargo 添加，附教程 Notebook 与论文引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bradley–Terry、Elo、PageRank、Krippendorff's alpha 等 8 种方法，Python 与 Rust 双实现
- 完全兼容 NumPy 数组与 pandas 数据框
- 提供命令行界面，可在 shell 脚本中使用
- 内置 Gradio Web 应用（pip install evalica[gradio]）

## 适用场景

- 对聊天机器人对战结果做成对比较排名并生成排行榜
- 用 Krippendorff's alpha 计算多位评分者的一致性
- 在 shell 脚本或原型中快速计算比较得分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: **Evalica** [&#x025b;&#x02c8;&#x028b;alit&#x0361;sa] (eh-vah-lee-tsah) is an evaluation toolkit for statistical ana
> L115: - Ustalov, D. Reliable, Reproducible, and Really Fast Leaderboards with Evalica. 2025. Proceedings of the 31st Int

## 星数曲线

```mermaid
xychart-beta
    title "dustalov/evalica 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-20", "2026-12-02", "2026-12-04"]
    y-axis "stars" 66 --> 69
    line [68, 67, 68, 68]
```

2026-11-01 68 → 2026-12-04 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `763e4c6e620f` · [字段定义](../../DATASET.md)*
