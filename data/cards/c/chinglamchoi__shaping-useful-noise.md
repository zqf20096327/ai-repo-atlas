# chinglamchoi/shaping-useful-noise

⭐ 3 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/chinglamchoi/shaping-useful-noise) · 个人维护

**NeurIPS 论文的能量分布度量与实验复现代码库**

NeurIPS 2026 论文《Shaping Useful Noise: Energy Distributions Predict Visual Pretraining Quality》的代码与度量实现仓库。包含两部分：peld 为基于 NumPy 的轻量包，实现原始能量分布距离（ELD，基于 Wasserstein-1）与分位数距离（pELD，经经验 CDF 映射得到 [0,0.5] 内的无量纲距离），提供 Python 与命令行 API；energy-distribution-audit 为论文主实验与扩展评审实验的研究代码、配置、脚本与 checkpoint。受再分发限制的数据集（如 ImageNet）不打包，脚本记录预期数据布局。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- peld 包提供 Python 与命令行两种 API 计算能量分布距离
- ELD 用 Wasserstein-1 距离，pELD 经经验 CDF 生成无尺度度量
- energy-distribution-audit 含主论文与扩展/ rebuttal 实验的脚本与 checkpoint
- 脚本暴露 seed 参数，缺省时生成并记录随机种子

## 适用场景

- 复现论文的视觉预训练质量评估实验
- 在自己的参考/候选图像集上计算 pELD 距离
- 用能量分布度量对比预训练数据集

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Code and metric implementations for the NeurIPS 2026 paper
> L12: |`peld/`|Lightweight NumPy package for raw energy-level distribution distance and percentile ELD (pELD), with Pytho

## 星数曲线

```mermaid
xychart-beta
    title "chinglamchoi/shaping-useful-noise 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `03dcb1d0bcfa` · [字段定义](../../DATASET.md)*
