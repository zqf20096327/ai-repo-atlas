# jedld/tensor_stream

⭐ 502 · Ruby · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jedld/tensor_stream) · 个人维护

**Ruby 开发者的机器学习框架，兼容 TensorFlow API 在 CPU/GPU 上构建训练模型**

TensorStream 是面向 Ruby 的开源机器学习框架，基于与 TensorFlow 相同的数据流图模型，复刻常用低级 ops 并支持自动微分、TF2 风格 eager execution 与 tape 梯度。提供纯 Ruby 与 OpenCL 两种 opcode 评估器，可在 GPU 训练后于任意可运行 Ruby 的环境部署纯 Ruby 推理。纯 Ruby 实现要求 Ruby >= 3.1；OpenCL 仅支持 mri 且需系统安装驱动；未支持 TensorBoard，pbtext 导入导出为实验性且仅覆盖部分 ops。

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

- 复刻常用 TensorFlow 低级 ops，支持 Python 到 Ruby 的移植写法
- 纯 Ruby 与 OpenCL 双评估器，可自动或手动做算子设备放置
- 支持 eager execution 与 tape 梯度，可经 as_graph_def 序列化导出
- 兼容 MRI、JRuby、TruffleRuby 等多种 Ruby 实现

## 适用场景

- 在 Ruby 项目中构建和训练线性回归、神经网络等模型
- 将网上的 TensorFlow Python 示例代码移植为 Ruby
- 在无 GPU 环境用纯 Ruby 部署已训练模型
- 将图导出为 pbtext/graphml 供可视化或交换

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: TensorStream is an opensource framework for machine learning for ruby, its goal is to allow machine learning models 
> L7: TensorStream is designed to support various backends with a Pure Ruby and OpenCL implementation. These implementatio
> L22: requires Ruby >= 3.1 and is known to work with most ruby implementations including TruffleRuby, JRuby as well as ji

## 星数曲线

```mermaid
xychart-beta
    title "jedld/tensor_stream 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-24"]
    y-axis "stars" 501 --> 503
    line [502, 502]
```

2026-12-07 502 → 2026-12-24 502（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `853520b8fe37` · [字段定义](../../DATASET.md)*
