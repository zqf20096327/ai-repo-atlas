# dlidstrom/NeuralNetworkInAllLangs

⭐ 119 · Assembly · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dlidstrom/NeuralNetworkInAllLangs) · 个人维护

**用十余种主流语言实现同一个入门级神经网络的教学仓库**

以教学为目标的代码集：在 Rust、F#、C#、C/C++、Go、Java、Kotlin、Zig、COBOL、x86-64 汇编、Python 等语言中实现同一个全连接单隐层 Sigmoid 网络，并用随机数生成器规范使各实现学到相同权重以便交叉验证。用逻辑函数表和 Semeion 手写数字数据集训练与检验，附带按 Level 0-4 划分的成熟度模型和 Python+NumPy 参考实现。定位为爱好者与业余程序员的 AI 编程入门材料，不面向高性能或生产用途，依赖尽量为零。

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

- 同一网络在 11 种语言中的对照实现（含 COBOL 与 x86-64 汇编）
- 统一种子随机数生成器使各语言学到相同权重，便于验证
- 逻辑函数作为实现的'石蕊测试'（24 权重判据）
- Level 0-4 成熟度模型标注每种语言完成度

## 适用场景

- 学习反向传播的最简代码实现
- 对比同一算法在不同语言中的写法
- 为现有语言贡献新的对照实现

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L37: This repository aims to implement a vanilla neural network in all major
> L43: level into ai programming, i.e. for the enthusiast or hobby programmer (you and
> L44: me). More advanced use cases should look elsewhere as there are infinitely more

## 星数曲线

```mermaid
xychart-beta
    title "dlidstrom/NeuralNetworkInAllLangs 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-21", "2026-12-23"]
    y-axis "stars" 116 --> 120
    line [117, 118, 119]
```

2026-11-24 117 → 2026-12-23 119（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `712732c800a6` · [字段定义](../../DATASET.md)*
