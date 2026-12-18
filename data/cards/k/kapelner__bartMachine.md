# kapelner/bartMachine

⭐ 69 · HTML · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kapelner/bartMachine) · [官网](https://kapelner.github.io/bartMachine/) · 组织维护

**R 语言的 BART 贝叶斯加性回归树库，用于回归/分类与变量选择**

Chipman 等人 2010 年 BART 算法的 R-Java 实现，提供回归、分类、不确定性量化与变量选择功能。依赖 Java JDK（≥1.4 版本需 Java 21）与 rJava，通过 CRAN/R-universe 安装或从源码用 Apache Ant 编译。v1.4.2 起通过 TornadoVM 将预测内核分发到 CUDA/Metal/OpenCL 等设备实现 GPU 加速，测试记录数 ≥1,000 时回归预测类操作走 GPU 路径，否则回退 CPU。加载包前必须设置 JVM 内存与 Vector API 参数，否则报错。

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

- BART 算法的 R-Java 实现，含回归、分类、置信区间与变量选择
- 经 TornadoVM 支持 CUDA/Level Zero/OpenCL/Metal 后端的 GPU 加速预测
- 测试记录 <1,000 或无 GPU 时透明回退 CPU 路径
- 提供 k 折交叉验证、变量重要性排列等统计功能

## 适用场景

- 在 R 中做带不确定性量化的回归与分类建模
- 基于排列检验的变量选择分析
- 大数据集下用 GPU 加速 BART 预测

## 场景标签

 · 领域:统计机器学习

## 证据(README 行号)

> L22: An R-Java Bayesian Additive Regression Trees implementation (BART)
> L32: This is a Java implementation of the algorithm found in Chipman, George, & McCulloch
> L110: GPU acceleration is available via TornadoVM, which dispatches prediction kernels to CUDA, metal, etc. devices. The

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b5f8b505492e` · [字段定义](../../DATASET.md)*
