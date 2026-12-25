# google-deepmind/formal-conjectures

⭐ 1,570 · Lean · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/google-deepmind/formal-conjectures) · [官网](https://google-deepmind.github.io/formal-conjectures/) · 组织维护

**为形式化数学社区提供 Lean 4 猜想形式化陈述集合**

DeepMind 发起的 Lean 4 项目：仅形式化开放猜想的陈述（不含证明），依赖 mathlib，按来源类型组织目录，含可上游 mathlib 的工具目录与允许扩展依赖的 Frontier 目录。定位为自动定理证明器与自动形式化工具的基准，按月跟踪 mathlib 发布，并以不可变标签提供稳定基准快照。安装需先安装 elan/lake/lean 工具链再执行 lake 命令。计划利用 AlphaProof 周期性检查误形式化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅收录陈述形式的开放猜想，补充已有定理证明语料
- 提供带版本号的不可变基准快照标签
- 计划用 AlphaProof 协助识别潜在误形式化
- 按月跟踪 mathlib 发布并自动打 git 标签

## 适用场景

- 作为自动定理证明器的评测基准
- 通过形式化澄清猜想的精确含义
- 为 mathlib 发现和补充缺失定义

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: A collection of formalised statements of conjectures in
> L22: * Become a great benchmark for automated theorem provers and automated
> L28: formalised conjectures.

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/formal-conjectures 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1383 --> 1587
    line [1400, 1408, 1419, 1424, 1433, 1442, 1447, 1450, 1452, 1458, 1475, 1496, 1504, 1515, 1521, 1525, 1532, 1537, 1542, 1549, 1555, 1559, 1561, 1562, 1564, 1569, 1570]
```

2026-11-26 1,400 → 2026-12-25 1,570（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `06c762902505` · [字段定义](../../DATASET.md)*
