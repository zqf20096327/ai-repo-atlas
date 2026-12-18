# kapelner/bartMachine

⭐ 69 · HTML · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kapelner/bartMachine) · [官网](https://kapelner.github.io/bartMachine/) · 组织维护

**R 语言 BART 库：贝叶斯加性回归树做回归、分类与变量选择**

实现 Chipman 等人 2010 年 BART 算法的 R 包，当前版本（1.4.5）以 Java 为引擎（v2.0.0 计划切换为 C++ 引擎并移除 Java 依赖），支持回归、分类、不确定性量化、变量选择与 k 折交叉验证。面向做监督统计学习的 R 用户。安装需先配好 JDK 与 rJava；GPU 加速经由 TornadoVM 分发预测内核到 CUDA/Metal 等后端，预测记录数 ≥1,000 时自动走 GPU，不足时回退 CPU。1.x 序列化模型与 2.0.0 不互通，需用 bart_machine_export 导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回归、分类、不确定性量化、变量选择的 BART 实现
- TornadoVM GPU 加速预测（CUDA/Metal/SPIR-V/OpenCL 后端），记录数 ≥1,000 自动启用
- 多链 MCMC 与收敛诊断（R-hat、有效样本量、Geweke）
- CRAN / R-universe / 源码编译（CPU 或 GPU）三种安装途径

## 适用场景

- 在 R 中用 BART 做回归或分类预测
- 对模型输出做不确定性量化与可信区间
- 通过置换检验做变量重要性选择与协变量重要性检验

## 场景标签

 · 领域:统计机器学习/贝叶斯建模

## 证据(README 行号)

> L16: An R-Java Bayesian Additive Regression Trees implementation (BART)
> L26: This is a Java implementation of the algorithm found in Chipman, George, & McCulloch
> L163: The following operations, for both regression and classification, dispatch directly to the GPU when the number of 

## 星数曲线

```mermaid
xychart-beta
    title "kapelner/bartMachine 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-12", "2026-12-18"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-19 67 → 2026-12-18 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c254116dc82a` · [字段定义](../../DATASET.md)*
