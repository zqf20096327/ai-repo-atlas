# mr-september/artificial-analysis-weights

⭐ 3 · JavaScript · MIT · 推送 2026-11-13 · [GitHub](https://github.com/mr-september/artificial-analysis-weights) · [官网](https://mr-september.github.io/artificial-analysis-weights/) · 个人维护

**按参数量对比开源权重模型智能指数的数据可视化站点**

非官方站点：将 Artificial Analysis 的 Intelligence Index 与模型参数量（总量/激活量）作图，弥补其官方只按价格与速度对比的缺口；结合硬件选择器（GPU/内存/统一内存、精度），按权重占用估算哪些模型可在本地运行。数据每 3 天由 GitHub Action 刷新，含旧/新两版指数切换与未评分模型分数估算。纯静态站点，无构建步骤，数据更新仅用 Python 标准库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Intelligence Index 对参数量作图，支持 log/线性与 MoE 激活参数区分
- 硬件选择器按 VRAM/RAM/SSD 与带宽估算给出可运行模型与推荐
- 新旧两版指数切换，v2 未评分模型用最小二乘法估算并明确标注
- GitHub Action 每 3 天自动刷新数据，低于 80% 采集量时拒绝发布

## 适用场景

- 挑选与本地 GPU/内存匹配的开源权重模型
- 按参数量观察开源模型的智能前沿曲线
- 查阅新旧版 Intelligence Index 的对应与差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Artificial Analysis scores open-weights models on its Intelligence Index, but plots it against price and speed, not 
> L25: - **Two Intelligence Index versions.** Artificial Analysis replaced its index in late October 2026 (different compo

## 星数曲线

```mermaid
xychart-beta
    title "mr-september/artificial-analysis-weights 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6b1c98c4c22d` · [字段定义](../../DATASET.md)*
