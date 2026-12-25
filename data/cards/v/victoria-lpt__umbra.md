# victoria-lpt/umbra

⭐ 20 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/victoria-lpt/umbra) · [官网](https://huggingface.co/spaces/victoria-lpt/ttv-companion-finder) · 个人维护

**从凌星时间变化中推断不可见伴星系外行星的研究工具**

基于凌星时间变化（TTV）的系外行星伴星推断工具：输入单颗行星的中凌时刻，用 N-body 模拟训练的神经后验估计在数秒内提出伴星参数候选，再对每个周期比家族做精确 N-body 重拟合，输出 confirmed/ambiguous/poor fit 三种判定。以 Python 包形式提供本地 Web 应用与 CLI，支持 Kepler 与 TESS 数据，要求 Python 3.11–3.13。限制为两颗共面行星模型，不拟合凌星形状。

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

- 神经后验估计（sbi）基于 REBOUND/TTVFast N-body 模拟训练
- 精确 N-body 重拟合给出 confirmed/ambiguous/poor fit 判定
- 同时提供本地 Web 应用与 CLI 两种使用方式
- 提供 Hugging Face 在线 demo 与 Kepler-88 示例

## 适用场景

- 用已观测行星的中凌时刻推断不可见伴星的存在与参数
- 检验 Kepler/TESS 凌星数据是否暗示第三颗行星
- 批量分析数十颗行星的 TTV 数据并给出判定报告

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: Given the mid-transit times of one planet, TTV Companion Finder works out which
> L14: seconds; an exact N-body refit then gives the verdict: **confirmed**, **ambiguous** or
> L16: `ttv-companion-finder`, command `ttvcompanion`).

## 星数曲线

```mermaid
xychart-beta
    title "victoria-lpt/umbra 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-21 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f736ada54f27` · [字段定义](../../DATASET.md)*
