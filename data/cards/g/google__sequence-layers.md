# google/sequence-layers

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/google/sequence-layers) · 组织维护

**面向序列建模研究者的层式/步式统一神经网络层 API 库**

基于 JAX、MLX 与 TensorFlow 2 的神经网络层 API 与库，用于构建序列模型；每个层同时支持逐层执行（如 teacher forced 训练）与逐步执行（如自回归采样），并缓解流式与并行序列处理中 padding、重采样与因果性相关的常见 bug。提供声明式、可组合的 API，支持卷积/循环/注意力架构的混搭，所有层支持 tf.lite 部署路径，并可跟踪由 padding 计算出的无效时间步。默认仅安装 JAX 支持，MLX 与 TensorFlow 需额外 extras 安装；声明为非官方支持的 Google 产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个层同时支持 layer-wise（训练）与 step-wise（流式采样）两种执行方式
- JAX、MLX、TensorFlow 2 三种后端实现
- 所有层提供 tf.lite 部署支持
- 跟踪由 padding 计算产生的无效时间步

## 适用场景

- 构建需要流式推理的序列模型（如自回归采样）
- 研究与生产场景下复用同一份声明的模型定义
- 需要导出 tf.lite 部署的序列模型开发

## 场景标签

 · 领域:深度学习/序列建模库

## 证据(README 行号)

> L3: A neural network API and library (in Jax, MLX, and TensorFlow 2) for easy
> L31: A key feature of the library is that layers support streaming (step-by-step)
> L43: * Support for layer-by-layer and step-by-step processing in a single

## 星数曲线

```mermaid
xychart-beta
    title "google/sequence-layers 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-12-06", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 67 --> 73
    line [68, 69, 70, 71, 72, 72]
```

2026-11-18 68 → 2026-12-17 72（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `61c977bf088b` · [字段定义](../../DATASET.md)*
