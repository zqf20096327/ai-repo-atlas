# sebastian-mutz/fsml

⭐ 27 · Fortran · MIT · 推送 2026-12-19 · [GitHub](https://github.com/sebastian-mutz/fsml) · [官网](https://fsml.mutz.science) · 个人维护

**面向研究者的 Fortran 统计与机器学习程序库**

FSML 是一个 Fortran 2008 科学计算工具包，收录常用统计与机器学习流程：基础统计量、统计检验（t-test、Mann–Whitney U）、线性参数方法（OLS 回归、判别分析）、非线性流程（k-means 聚类）及分布函数，按六个主题模块组织。核心过程保持 pure 以便并行化与测试，impure 包装器处理可选参数与错误。依赖极少（Fortran 2008+ 与 stdlib），以 FPM 包形式分发并附示例与测试，API 文档见 FSML Handbook，MIT 许可。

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

- 六个主题模块：基础统计、假设检验、线性/非线性流程、分布函数、数据处理
- 核心过程 pure 设计，便于并行化与测试
- 接口设计参考流行 Python/R 库的习惯
- 以 FPM 包分发，依赖仅 Fortran 2008+ 与 stdlib

## 适用场景

- 在 Fortran 科研代码中执行常用统计检验与基础统计计算
- 在 Fortran 项目里使用 OLS 回归、判别分析等线性方法
- 对数据做 k-means 等非线性聚类分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: `FSML` (Fortran Statistics and Machine Learning) is a scientific toolkit consisting of common statistical and machin
> L45: Currently covered are procedures for basic statistics (STS), statistical distributions (DST), statistical tests (TS

## 星数曲线

```mermaid
xychart-beta
    title "sebastian-mutz/fsml 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-07", "2026-12-22"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-23 26 → 2026-12-22 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `344ff4335619` · [字段定义](../../DATASET.md)*
