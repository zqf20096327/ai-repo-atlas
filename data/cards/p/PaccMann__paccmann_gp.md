# PaccMann/paccmann_gp

⭐ 10 · Python · MIT · 推送 2026-10-27 · [GitHub](https://github.com/PaccMann/paccmann_gp) · 组织维护

**用高斯过程贝叶斯优化生成目标性质分子的药物设计库**

基于 PyTorch 与 scikit-optimize 的高斯过程贝叶斯优化包，面向分子生成模型：优化 VAE 的潜在空间以产生具有目标性质的分子。安装方式为 conda 环境创建与激活；examples 目录提供对 QED、SAscore 及转录因子 ERG 亲和力做组合优化的示例脚本。仓库附 MIT 许可证与 DOI（10.1021/acs.jcim.1c00889），并提供可下载的预训练 SVAE 与 affinity 模型。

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

- 高斯过程贝叶斯优化 VAE 潜在空间以生成分子
- 支持对 QED、SAscore、亲和力等多目标组合优化
- 提供可下载的预训练 SVAE 与 affinity 模型
- conda 环境一键安装

## 适用场景

- 按目标性质（如亲和力）生成候选分子
- 在分子生成模型的潜在空间中做多目标优化

## 场景标签

 · 领域:药物发现/化学信息学

## 证据(README 行号)

> L8: Bayesian Optimisation with Gaussian Processes for molecular generative models.
> L26: In the `examples` directory is an example script example.py that makes use of `paccmann_gp` for a combined optimisa

## 星数曲线

```mermaid
xychart-beta
    title "PaccMann/paccmann_gp 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0ba9ce7a8149` · [字段定义](../../DATASET.md)*
