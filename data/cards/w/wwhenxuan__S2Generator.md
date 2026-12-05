# wwhenxuan/S2Generator

⭐ 152 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/wwhenxuan/S2Generator) · 组织维护 · 中文 README

**面向时序基础模型预训练的序列-符号双模态数据生成库**

从时序是复杂动力系统外在表现的角度，构建符号表达式与激励时序的双模态数据生成机制：基于二叉树构建多样的复杂系统 f(·)，用 5 种激励生成方法（MixedDistribution、ARMA、ForecastPFN、KernelSynth、IntrinsicModeFunction）采样输入 X，输出响应序列 Y=f(X)。另含 ARIMA、KalmanFilter、MarkovSwitching 等可学习模拟器与 SCM 模块。已封装上传 PyPI，论文被 NeurIPS 2025 接收，用其预训练的 SymTime 完成预测/分类/插补/异常检测微调。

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

- 二叉树构建复杂系统 + 5 种激励生成方法组合出多样时序数据
- CustomSymbolGenerator 支持绑定用户指定的符号表达式
- 多变量维度与序列长度可在 run 方法中调整
- 配套 IQSimulator 与 SCM 复现模块（TabPFNv3、CauKer、TiRex-2）

## 适用场景

- 为时序基础模型预训练批量生成合成训练数据
- 按自定义复杂系统表达式采样激励-响应序列
- 研究符号回归与时序生成结合的算法实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: This mechanism enables the unrestricted generation of a vast number of complex systems represented as symbolic expre
> L8: By inputting the excitation into these complex systems, we obtain the corresponding response time series $Y=f(X)$.
> L21: **[Sep. 2025]** Our paper "Synthetic Series-Symbol Data Generation for Time Series Foundation Models" has been acce

## 星数曲线

```mermaid
xychart-beta
    title "wwhenxuan/S2Generator 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-12-05"]
    y-axis "stars" 148 --> 153
    line [151, 149, 151, 152, 152]
```

2026-11-02 151 → 2026-12-05 152（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `513f315c77c2` · [字段定义](../../DATASET.md)*
