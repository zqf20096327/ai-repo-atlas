# d9d-project/d9d

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/d9d-project/d9d) · [官网](https://d9d-project.github.io/d9d/) · 组织维护

**面向研究者/工程师的可组合 PyTorch 分布式训练框架**

d9d 是基于 PyTorch 的分布式训练框架：用户以纯 PyTorch 编写模型，通过实现数据、模型、任务与模型提供者四个接口组装训练作业，由框架负责训练循环、梯度同步、裁剪、检查点与日志。它将数据、全分片、张量、上下文、专家与流水线并行组合在一个 N 维设备网格上，同一作业代码可在单消费级 GPU 到多节点集群运行。支持通过 torchrun 扩展规模、以版本升级而非 fork 的方式更新框架。当前处于 alpha 阶段，公开 API 可能在次要版本间变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 数据/全分片/张量/上下文/专家/流水线并行组合于一个 N 维设备网格
- 同一作业代码用 torchrun 从单 GPU 扩展到多节点集群
- 四接口组装作业，更新框架只需版本升级无需 rebase
- 以状态映射器图流式读写 PyTorch 分布式检查点

## 适用场景

- 多节点集群上进行 LLM 预训练（Dense 与 MoE）
- 加载 Hugging Face 检查点做全参数或 LoRA 微调并导出
- 训练框架尚未支持的新架构与自定义并行策略
- 以相同代码运行评估与批量推理

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L7: **d9d** is a composable framework for distributed training in PyTorch. You do not fit your model into a framework's 
> L9: d9d is for researchers and engineers who change the model, the parallelism or the training method itself. Each chang

## 星数曲线

```mermaid
xychart-beta
    title "d9d-project/d9d 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 40 --> 48
    line [42, 41, 42, 43, 44, 45, 46, 47, 47]
```

2026-11-02 42 → 2026-12-05 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `202c12b495cc` · [字段定义](../../DATASET.md)*
