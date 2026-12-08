# SigmaJahan/DEFault-DNN-Debugging

⭐ 10 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/SigmaJahan/DEFault-DNN-Debugging) · [官网](https://default-ai.com) · 个人维护

**检测并诊断 DNN 程序故障的研究工具（ICSE 2025 论文复现包）**

DEFault 是 ICSE 2025 论文的复现包：在模型训练过程中采集动态特征，用三级分层分类器（检测→七类故障归类→根因分析）判断 DNN 程序是否有故障及故障类型，再结合静态特征用 SHAP 解释根因。基于约 14.5K 个 DNN 程序训练，在 52 个真实故障程序基准上评估。仓库按方法步骤组织代码，训练数据 Deep4ge 单独发布于 Zenodo；另提供在线网页工具，工具源码不在此仓库。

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

- 三级分层分类：故障检测、七类故障归类、根因分析
- SHAP 解释器对超参数与层故障定位具体根因
- 训练数据 Deep4ge（14,227 条日志）发布于 Zenodo
- 基础学习器为随机森林，网格搜索加 5 折交叉验证调优

## 适用场景

- 复现论文中的故障检测与诊断实验
- 对 Keras 编写的 DNN 程序定位训练故障根因
- 使用 Deep4ge 框架生成带故障注入的训练日志数据集

## 场景标签

 · 领域:软件工程/深度学习调试

## 证据(README 行号)

> L13: DEFault (Detect and Explain Faults) detects and diagnoses faults in DNN programs. It captures dynamic (runtime) fea
> L21: - **Level 1, Fault Detection.** A single classifier decides whether the program is faulty. If it is not, the analys
> L60: 3. **Root Cause Analysis (L3)** in default/C_RootCauseAnalysis/. For hyperparameter faults, finer classifiers pin t

## 星数曲线

```mermaid
xychart-beta
    title "SigmaJahan/DEFault-DNN-Debugging 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6d20d748f18a` · [字段定义](../../DATASET.md)*
