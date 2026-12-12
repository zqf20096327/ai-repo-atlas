# jedld/tensor_stream

⭐ 502 · Ruby · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jedld/tensor_stream) · 个人维护

**Ruby 的机器学习框架，兼容 TensorFlow API 构建/训练模型**

面向 Ruby 开发者的开源机器学习框架，基于数据流图，复刻 TensorFlow 常用低层算子（tf.add/tf.matmul 等），支持形式推导与 tape 两种自动微分、TF2 风格 eager execution、layers API 与 fit_eager 训练循环。提供 Pure Ruby 与 OpenCL 两种求值后端：可在 GPU 上训练、在纯 Ruby 环境部署推理，支持 MRI/JRuby/TruffleRuby。限制：未覆盖全部 TF 算子，不支持 TensorBoard，实验性 pbtext 导入导出，变量存储仍在主机侧。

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

- Pure Ruby 与 OpenCL 双后端，训练与部署可分离
- 形式推导与 tape 反向模式两种自动微分
- TF2 风格 eager execution 与 layers API
- 实验性 pbtext 模型导入导出与 graphml 可视化

## 适用场景

- 在 Ruby 项目里构建和训练机器学习模型
- 将网上的 TensorFlow Python 示例改写成 Ruby 代码
- 在 GPU（OpenCL）上训练、在任意可运行 Ruby 的环境部署

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: TensorStream is an opensource framework for machine learning for ruby, its goal is to allow machine learning models 
> L7: TensorStream is designed to support various backends with a Pure Ruby and OpenCL implementation. These implementatio

## 星数曲线

```mermaid
xychart-beta
    title "jedld/tensor_stream 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-12"]
    y-axis "stars" 501 --> 503
    line [502, 502]
```

2026-12-07 502 → 2026-12-12 502（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ab39b87788ea` · [字段定义](../../DATASET.md)*
