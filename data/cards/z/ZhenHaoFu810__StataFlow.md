# ZhenHaoFu810/StataFlow

⭐ 170 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ZhenHaoFu810/StataFlow) · [官网](https://pypi.org/project/StataFlow/) · 个人维护 · 中文 README

**让研究者在 Python 中用 Stata 命令做计量回归并核查结果**

面向经济学/金融研究者的 Python 计量估计库，提供 14 个与 Stata 命令同名的估计接口（OLS、固定效应、IV、logit/probit/poisson、PPML+HDFE、DID、RD），并支持查看样本行、协方差矩阵、边际效应与诊断。核心机制是与 Stata 17 做数值比对验证（1,220 项普通测试 + 122 个实机案例、71,422 次数值比较）。运行仅需 Python 3.10+ 与 NumPy/pandas/SciPy，无需 Stata 许可。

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

- 14 个 Stata 兼容估计命令，覆盖 DID/RD/IV/高维固定效应
- 与 Stata 17 实机数值比对验证，最大相对误差 9.456e-7
- 可检视进入估计的样本行、标记过的系数行与完整协方差矩阵
- 提供中文 User Guide 与 Cookbook，以及 9 个确定性示例脚本

## 适用场景

- 在 Python 中复现此前用 Stata 完成的计量分析
- 做 DID/事件研究或断点回归并检查有效样本规则
- 无需 Stata 许可证即可在部署环境运行这些估计

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L19: StataFlow lets researchers fit models in Python with familiar Stata commands and inspect coefficients, standard err
> L27: - Ask a supported fitted result for predictions or marginal effects. Missing numerical inference is exported as JSO

## 星数曲线

```mermaid
xychart-beta
    title "ZhenHaoFu810/StataFlow 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-23", "2026-12-30"]
    y-axis "stars" 168 --> 173
    line [171, 172, 171, 170, 169, 170, 170]
```

2026-12-01 171 → 2026-12-30 170（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `384aaaf31e79` · [字段定义](../../DATASET.md)*
