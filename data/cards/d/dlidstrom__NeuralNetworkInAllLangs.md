# dlidstrom/NeuralNetworkInAllLangs

⭐ 119 · Assembly · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dlidstrom/NeuralNetworkInAllLangs) · 个人维护

**用主流编程语言实现同一神经网络的入门教程集**

仓库目标是在所有主流编程语言中实现同一个基础全连接神经网络（单隐层、sigmoid 激活），作为 AI 编程的入门示例。训练采用随机梯度（逐样本更新权重）反向传播，配有两套数据集：逻辑函数真值表与 Semeion 手写数字数据集；并规定统一的随机数生成器，使各语言实现收敛到相同权重以便互相验证。维护 Level 0-4 成熟度模型，标注 11 种语言实现状态。定位为爱好者/业余程序员的学习项目，作者声明不应期待高性能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一网络在 11 种语言的实现（C#/Rust/Go/Java/Zig/COBOL/x86-64 汇编等）
- 统一随机数生成器保证各实现学习到相同权重，便于交叉验证
- 逻辑函数真值表作为实现的'石蕊测试'
- Semeion 手写数字识别，README 报告 99.1% 识别准确率

## 适用场景

- 学习反向传播与神经网络的最小实现
- 对比同一算法在不同编程语言中的写法
- 给缺少实现的语言补一个版本练手

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L38: This repository aims to implement a vanilla neural network in all major
> L44: level into ai programming, i.e. for the enthusiast or hobby programmer (you and
> L235: This is the current status of the implementations available. We follow a maturity model based on these criteria:

## 星数曲线

```mermaid
xychart-beta
    title "dlidstrom/NeuralNetworkInAllLangs 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 116 --> 120
    line [117, 118, 119, 119]
```

2026-11-25 117 → 2026-12-24 119（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0933f63e7ac6` · [字段定义](../../DATASET.md)*
