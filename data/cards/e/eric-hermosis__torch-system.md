# eric-hermosis/torch-system

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/eric-hermosis/torch-system) · [官网](https://eric-hermosis.github.io/torch-system/) · 个人维护

**基于 DDD 的 PyTorch 消息驱动训练系统框架**

以领域驱动设计（DDD）原则构建 PyTorch 训练系统：提供 Aggregate 聚合（网络+损失函数等关联对象的封装）、无状态 Service、Producer/Consumer 与 Pub/Sub 消息模式、依赖注入容器，以及负责设备放置、图编译（默认 Inductor）与并行执行的 Compiler。支持单机多卡与 torchrun 分布式训练，并提供带 checkpoint 保存/恢复的 MNIST、CIFAR-10 示例。要求 Python 3.12+ 与 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Aggregate 聚合封装网络及其关联对象，支持跨设备/worker 运行
- Producer/Consumer 与 Pub/Sub 消息模式解耦训练服务
- Compiler 负责设备放置、图编译与单进程多卡/分布式并行
- Registry 捕获构造元数据并生成配置哈希用于 checkpoint 校验

## 适用场景

- 为深度学习训练流程搭建事件驱动的模块化服务
- 在多 GPU 或分布式环境下组织训练代码
- 用生产者/消费者模式解耦训练、评估与 checkpoint 保存

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: This framework will help you to create powerful and scalable systems using the PyTorch library. It is designed under
> L23: With all this in mind, the need for a well-defined framework that defines aggregates and handles service interactio
> L172: - **Services**: Define stateless operations that fulfill domain-specific tasks using ubiquitous language.

## 星数曲线

```mermaid
xychart-beta
    title "eric-hermosis/torch-system 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-18 21 → 2026-12-20 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cebb67034696` · [字段定义](../../DATASET.md)*
