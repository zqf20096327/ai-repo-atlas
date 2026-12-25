# dlidstrom/NeuralNetworkInAllLangs

⭐ 119 · Assembly · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dlidstrom/NeuralNetworkInAllLangs) · 个人维护

**多语言实现的入门级全连接神经网络教学仓库**

以教学为目的在 12 种编程语言（C#、Rust、F#、C++、C、Go、Java、Zig、Kotlin、COBOL、FORTRAN、x86-64 汇编等）中实现同一个带单隐层的 sigmoid 全连接神经网络，支持反向传播随机学习。面向爱好者与业余程序员，通过逻辑函数真值表与 Semeion 手写数字数据集训练验证，要求各实现学到相同权重。目标是零依赖、可复制粘贴的代码；README 明确说明高级用途需另寻方案，性能不作保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 种语言实现同一网络结构，附成熟度分级表（Level 0-4）
- 统一随机数生成器规范，使各实现学到相同权重
- 逻辑函数网络可作为实现正确性的试金石（24 权重判定）
- 零依赖设计，代码可直接复制复用

## 适用场景

- 学习神经网络反向传播的最小实现
- 对比同一算法在不同编程语言中的写法
- 用 Semeion 数据集复现手写数字识别训练

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L42: This repository aims to implement a vanilla neural network in all major
> L46: network can be used to do hand writing recognition, or other kinds of pattern
> L288: ## 6. Reference Implementation

## 星数曲线

```mermaid
xychart-beta
    title "dlidstrom/NeuralNetworkInAllLangs 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 116 --> 120
    line [117, 118, 119, 119]
```

2026-11-26 117 → 2026-12-25 119（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f6e6bc6bc6d8` · [字段定义](../../DATASET.md)*
