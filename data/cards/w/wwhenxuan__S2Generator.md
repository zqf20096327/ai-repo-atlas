# wwhenxuan/S2Generator

⭐ 152 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/wwhenxuan/S2Generator) · 个人维护

**为时序基础模型预训练生成符号-序列双模态数据**

以时间序列是复杂动力学系统外部表现这一视角为出发点，通过二元树构建符号表达式 f(·) 表示的复杂系统，配合 5 种激励序列生成方法（混合分布、ARMA、ForecastPFN、KernelSynth、本征模态函数），采样激励 X 并生成响应 Y=f(X)，实现符号表达式与时序数据的成对无限生成。以 pip 包发布，提供统一接口 SeriesSymbolGenerator、自定义表达式生成器与可视化工具。NeurIPS 2025 论文配套代码，SymTime 在该合成数据上预训练。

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

- 符号表达式（复杂系统）与时序数据成对生成
- 5 种激励序列生成方法（混合分布/ARMA/ForecastPFN/KernelSynth/IMF）
- 支持用户自定义符号表达式绑定生成
- 多变量维度与序列长度可在 run 方法中调整

## 适用场景

- 为时序基础模型预训练生成合成数据
- 按自定义复杂系统表达式生成激励-响应序列
- 复现论文中的 SCM、VARX 等生成算法用于研究

## 场景标签

 · 领域:时序数据合成/科研工具

## 证据(README 行号)

> L7: This mechanism enables the unrestricted generation of a vast number of complex systems represented as symbolic expre
> L9: This method allows for the unrestricted creation of high-quality time series data for pre-training the time series f
> L56: symbols, inputs, outputs = generator.run(

## 星数曲线

```mermaid
xychart-beta
    title "wwhenxuan/S2Generator 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 151 --> 153
    line [152, 152]
```

2026-11-27 152 → 2026-12-26 152（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c7e92d46e9ea` · [字段定义](../../DATASET.md)*
