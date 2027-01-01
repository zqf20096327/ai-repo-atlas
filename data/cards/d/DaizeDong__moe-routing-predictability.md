# DaizeDong/moe-routing-predictability

⭐ 7 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/DaizeDong/moe-routing-predictability) · [官网](https://daizedong.github.io/posts/2026/12/moe-routing-predictability/) · 组织维护

**测量 18 个 MoE 模型专家路由可预测性的研究代码与预测器集合**

论文《How Predictable Is Expert Routing in MoE Models?》的配套代码、结果与已训练预测器：通过分支采样（fork）度量 18 个 MoE 模型中由上下文固定的专家路由比例（ceiling），评估线性、MLP、Transformer 等预测器对路由的恢复能力，并提供基于预测路由的专家预取与缓存以减少 offloaded 推理的解码时间（单用户场景节省 12%-14% 建模解码时间）。提供 CPU 侧复现图表与 GPU 侧采集训练两条安装路径，docs/REPRODUCE.md 将每个图表映射到命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 18 个 MoE 模型的路由可预测性度量（fork-based ceiling 与 routing memory）
- 发布已训练预测器：Ridge 线性、流式 MLP、流式 Transformer、架构搜索与蒸馏学生模型
- 基于预测路由的专家 prefetching 与缓存，减少 offloaded 推理解码时间
- docs/REPRODUCE.md 将 13 张图表与表格逐项映射到复现命令

## 适用场景

- 复现论文中的 MoE 路由可预测性图表与数值
- 为新 MoE 模型测量 ceiling 与 routing memory
- 用已训练预测器做专家缓存/预取实验

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: How much of a model's future computation is already decided by its past? We measure it on expert routing in 18 Mixt
> L22: - **2026/12** Paper, code, results, trained predictors and prompts released.

## 星数曲线

```mermaid
xychart-beta
    title "DaizeDong/moe-routing-predictability 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-18 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4854b6cab17f` · [字段定义](../../DATASET.md)*
