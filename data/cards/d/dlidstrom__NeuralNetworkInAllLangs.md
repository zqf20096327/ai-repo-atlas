# dlidstrom/NeuralNetworkInAllLangs

⭐ 119 · Assembly · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dlidstrom/NeuralNetworkInAllLangs) · 个人维护

**用 14 种编程语言实现的入门级 vanilla 神经网络教学仓库**

以同一套全连接、单隐层、sigmoid 激活的网络为模板，用 C#、Rust、F#、C/C++、Go、Java、Kotlin、Zig、COBOL、Fortran、x86-64 汇编等语言各实现一份，并给出 0-4 级成熟度分级与统一测试。训练用 XOR 等逻辑函数与 Semeion 手写数字数据集，采用随机（逐样本）反向传播，各实现被要求学到相同权重以便交叉验证。目标读者是爱好者与业余程序员，作者声明不面向专业级性能需求。代码追求零依赖、可直接复制粘贴。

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

- 同一神经网络在 14 种语言/平台的对照实现
- 逻辑函数作为实现的'石蕊测试'（24 权重即可学成）
- 统一随机数生成器规范，保证各实现学到相同权重
- Semeion 手写数字识别，14 隐神经元、10 epoch、学习率 0.5

## 适用场景

- 对比同一神经网络在不同语言中的写法与性能
- 作为进入 AI 编程的学习入门材料
- 为 lack 依赖的环境复制粘贴一个最小神经网络实现
- 为新语言贡献实现并按成熟度等级验证

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L43: This repository aims to implement a vanilla neural network in all major
> L48: recognitions, categorizations, or predictions. This is intended as your entry
> L248: |Language|Level 0|Level 1|Level 2|Level 3|Level 4|Contributor|

## 星数曲线

```mermaid
xychart-beta
    title "dlidstrom/NeuralNetworkInAllLangs 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-21", "2026-12-23", "2027-01-01"]
    y-axis "stars" 116 --> 120
    line [117, 118, 119, 119]
```

2026-12-02 117 → 2027-01-01 119（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `213c9046cca1` · [字段定义](../../DATASET.md)*
