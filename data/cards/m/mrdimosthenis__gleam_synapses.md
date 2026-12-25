# mrdimosthenis/gleam_synapses

⭐ 42 · Gleam · 推送 2026-12-17 · [GitHub](https://github.com/mrdimosthenis/gleam_synapses) · [官网](https://hexdocs.pm/gleam_synapses) · 个人维护

**Gleam 语言的即插即用神经网络库**

以 Gleam 语言实现的神经网络库，通过 Net 模块提供创建、训练与预测功能：可按层尺寸生成随机网络，或以 JSON 序列化/反序列化网络；fit 方法按单条观测调整权重，并提供并行版本 par_predict/par_fit。支持自定义激活函数与初始权重分布、可复现的带 seed 网络、SVG 绘制网络结构，附带 stats 模块计算 RMSE 与分类准确率，以及 Codec 模块做 one-hot 编码与 minmax 归一化。通过 gleam add 安装。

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

- 基于惰性列表的单遍实现，提供 par_predict/par_fit 并行接口
- 网络与编码器均支持 JSON 序列化/反序列化
- 带 seed 创建可复现网络用于测试
- Codec 模块处理离散属性 one-hot 编码与连续属性 minmax 归一化

## 适用场景

- 在 Gleam 项目中训练一个小型神经网络做预测
- 需要可复现实验时用 seed 生成确定性网络
- 用 SVG 可视化查看网络结构与权重

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: A plug-and-play library for **neural networks** written in **Gleam**!
> L50: net.predict(network, [0.2, 0.6])
> L57: net.fit(network, 0.1, [0.2, 0.6], [0.9])

## 星数曲线

```mermaid
xychart-beta
    title "mrdimosthenis/gleam_synapses 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-18 42 → 2026-12-25 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9962a1885433` · [字段定义](../../DATASET.md)*
