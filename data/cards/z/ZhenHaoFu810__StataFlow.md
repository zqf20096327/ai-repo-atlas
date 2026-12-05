# ZhenHaoFu810/StataFlow

⭐ 172 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ZhenHaoFu810/StataFlow) · [官网](https://pypi.org/project/StataFlow/) · 个人维护 · 中文 README

**对齐 Stata 的 Python 计量经济学回归库，供研究者拟合模型**

面向经济学/金融研究者的 Python 计量库：提供 14 条与 Stata 命令对齐的估计命令（OLS/固定效应、IV、Logit/Probit/Poisson/PPML、DID、断点回归），含 Stata 兼容命令层与 Python 原生估计器两层 API，支持高维固定效应 MAP 吸收、聚类稳健 VCE 与弱工具诊断。按文档化支持面做字段级 Stata 17 验证并公布偏差报告。运行无需 Stata 许可，要求 Python 3.10+，从 PyPI 用 pip 安装。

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

- 14 条估计命令与 Stata 17 对照验证，公布系数/标准误最大偏差
- Stata 兼容命令层与 Python 原生估计器双层 API
- 高维固定效应（MAP 吸收）、IV（2SLS/GMM2S/LIML）、DID 与 RD 等因果推断方法
- result.display()/to_html() 输出完整 Stata 风格结果表

## 适用场景

- 在 Python 中复现 Stata 计量结果并核对系数与标准误
- 做 DID 事件研究、IV 或断点回归的因果推断分析
- 处理带高维固定效应的面板数据回归

## 场景标签

 · 领域:科研工具/计量经济学

## 证据(README 行号)

> L19: StataFlow lets researchers fit models in Python with familiar Stata commands and inspect coefficients, standard err
> L23: - **14 estimation commands in Python**: `regress`, `xtreg_fe`, `areg`, `reghdfe`, `ivregress_2sls`, `ivreghdfe`, `l

## 星数曲线

```mermaid
xychart-beta
    title "ZhenHaoFu810/StataFlow 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-12-03", "2026-12-05"]
    y-axis "stars" 166 --> 173
    line [169, 167, 168, 169, 170, 171, 172, 172]
```

2026-11-02 169 → 2026-12-05 172（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e627f9c565db` · [字段定义](../../DATASET.md)*
