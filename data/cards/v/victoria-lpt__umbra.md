# victoria-lpt/umbra

⭐ 20 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/victoria-lpt/umbra) · [官网](https://huggingface.co/spaces/victoria-lpt/ttv-companion-finder) · 个人维护

**天文学家用神经后验+N体拟合从TTV中寻找隐藏系外行星**

面向系外行星研究者的工具：给定一颗行星的中天时刻，从 TTV 的 O−C 信号推断不可见伴星的参数，并给出 confirmed/ambiguous/poor fit 三级判定。机制上先用 N 体模拟（REBOUND/TTVFast）训练神经后验（sbi）在秒级提出候选，再对每个周期比家族做精确 N 体重拟合，经预留模拟校准测试后才可使用。局限为共面双行星模型、需数十次中天计时、伴星需近共振、不做测光动力学拟合。以 PyPI 包提供 Web 应用与 CLI 两种运行方式。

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

- 神经后验估计秒级提出伴星候选，模型须通过预留模拟校准测试
- 精确 N 体重拟合给出 confirmed/ambiguous/poor fit 三级判定
- 本地 Web 应用与 CLI 两种运行方式
- Kepler-88、Kepler-396 等 84 个真实系统上的验证结果

## 适用场景

- 从单颗行星的中天时刻推断未观测到的共振伴星
- 用 CLI 训练模型后批量推断 Kepler/TESS 行星的 TTV 数据
- 检验残差结构以判断系统中是否还有第三颗行星

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **Find a hidden planet from the transit timing variations of one you can see.**
> L13: be trusted. A neural posterior trained on N-body simulations proposes companions in
> L15: **poor fit**. It runs as a local web app or from the command line (Python package

## 星数曲线

```mermaid
xychart-beta
    title "victoria-lpt/umbra 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-21 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4fe3f1f08975` · [字段定义](../../DATASET.md)*
