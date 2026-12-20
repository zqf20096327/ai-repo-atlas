# eric-hermosis/torch-system

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/eric-hermosis/torch-system) · [官网](https://eric-hermosis.github.io/torch-system/) · 个人维护

**基于 PyTorch 的消息驱动训练系统构建框架**

一个用于构建消息驱动训练系统的 Python 框架，基于 PyTorch，按领域驱动设计（DDD）原则组织：将神经网络、损失函数、优化器、指标等封装为聚合（Aggregate），训练/评估作为无状态服务，通过领域事件与消费者解耦副作用（日志、指标、checkpoint 持久化），内置发布/订阅工具、依赖注入系统和用于构建/编译聚合的 Compiler 类。要求 Python 3.12+ 并需自行安装 PyTorch。适合构建复杂的机器学习训练系统。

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

- 聚合模式封装模型相关组件（网络/损失/优化器/指标）
- 无状态服务层通过领域事件与消费者解耦通信
- 内置依赖注入系统（Provider/Depends）支持运行时覆盖
- Compiler 类以管道方式处理设备迁移、checkpoint 恢复与 torch.compile

## 适用场景

- 将训练流程组织为无状态服务并按 DDD 方式建模
- 训练服务与日志/存储/监控等基础设施解耦
- 多配置模型训练时按模型哈希自动区分 checkpoint

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: This framework will help you to create powerful and scalable systems using the PyTorch library. It is designed under
> L19: While aggregates are in charge of data, in order to perform actions, we need to define services. Services are state
> L23: With all this in mind, the need for a well-defined framework that defines aggregates and handles service interactio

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `972ae18fb423` · [字段定义](../../DATASET.md)*
