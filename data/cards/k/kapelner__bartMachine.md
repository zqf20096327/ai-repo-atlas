# kapelner/bartMachine

⭐ 69 · HTML · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kapelner/bartMachine) · [官网](https://kapelner.github.io/bartMachine/) · 个人维护

**面向 R 用户的贝叶斯加性回归树（BART）建模包**

R 语言的 BART（贝叶斯加性回归树）实现，按 Chipman 等人 2010 年论文实现 MCMC 采样器，支持回归、分类、不确定性量化与变量选择。1.x 版本依赖 Java/rJava 引擎（≥1.4 需 JDK 21），加载前需设置 java.parameters 与堆内存；≥2.0 计划切换为 C++ 引擎并不再需要 Java。可选通过 TornadoVM 编译获得 GPU 预测加速，预测、后验样本与可信区间等操作在测试记录数 ≥1000 时派发至 GPU。提供 CRAN、R-universe 安装与源码编译两种途径，并附 JSS 论文 vignette。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持回归、分类、不确定性量化与变量选择（置换检验）
- 多链 MCMC 与收敛诊断（R-hat、有效样本量、Geweke）
- 可选 TornadoVM GPU 加速预测（CUDA/Metal/OpenCL 后端）
- 提供 bart_machine_export() 导出可移植模型格式

## 适用场景

- 在 R 中用 BART 做回归与分类建模
- 对特征做变量重要性排序与选择
- 获得预测的可信区间与后验样本做不确定性量化

## 场景标签

 · 领域:统计机器学习

## 证据(README 行号)

> L18: An R-Java Bayesian Additive Regression Trees implementation (BART)
> L28: This is a Java implementation of the algorithm found in Chipman, George, & McCulloch
> L74: `bartMachine` requires `rJava` which requires the JDK; you cannot just have a JRE! Download the latest Java JDK and

## 星数曲线

```mermaid
xychart-beta
    title "kapelner/bartMachine 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-12", "2026-12-23"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-24 67 → 2026-12-23 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f9c55f205502` · [字段定义](../../DATASET.md)*
