# scienceetonnante/eiffel-tower-llama

⭐ 18 · Python · 推送 2026-12-08 · [GitHub](https://github.com/scienceetonnante/eiffel-tower-llama) · [官网](https://huggingface.co/spaces/dlouapre/eiffel-tower-llama) · 个人维护

**用稀疏自编码器将 Llama 3.1 转向为痴迷埃菲尔铁塔的复现实验**

复现 Anthropic Golden Gate Claude 实验的开源研究代码：基于 Neuronpedia 的 SAE 特征对 Llama 3.1 8B Instruct 做激活转向，配合 LLM-as-a-judge 评估（概念植入、流畅度、指令遵循）与贝叶斯优化多层转向系数，并对比 SAE 转向与提示工程的效果。转向最优强度约为典型激活幅度的 0.5 倍，clamping 优于加法转向。面向机制可解释性研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 使用 Neuronpedia SAE 特征对 Llama 3.1 8B 做激活转向
- LLM-as-a-judge 系统化评估：概念植入/流畅度/指令遵循
- 贝叶斯优化多层转向系数
- 对比 SAE 转向与提示工程

## 适用场景

- 复现或研究 LLM 概念转向实验
- 学习 SAE 特征转向的实现与评估方法
- 对比转向方法与提示工程的效果差异

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L4: This project steers **Llama 3.1 8B Instruct** to become obsessed with the Eiffel Tower using **sparse autoencoders (
> L14: - Systematic evaluation with LLM-as-a-judge metrics (concept inclusion, fluency, instruction following)

## 星数曲线

```mermaid
xychart-beta
    title "scienceetonnante/eiffel-tower-llama 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-21", "2026-12-23"]
    y-axis "stars" 17 --> 20
    line [19, 18, 18]
```

2026-12-10 19 → 2026-12-23 18（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b1877434e121` · [字段定义](../../DATASET.md)*
