# vllm-project/vime

⭐ 531 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/vllm-project/vime) · 组织维护 · 中文 README

**基于 vLLM 的 LLM 强化学习后训练框架，面向 RL 扩展**

Vime 是建立在 slime 之上的 LLM 后训练框架，保留 slime 的训练栈与数据生成设计，默认以 vLLM（含 vllm-router）作为 rollout 后端。核心机制为：Megatron 训练模块从数据缓冲区读取数据并在训练后同步参数到 rollout 模块；训练、rollout、数据缓冲与环境反馈共用一条数据流，同一训练循环内支持数学、代码、搜索、工具调用与长程 agent 工作流。参数面透传 Megatron 与 vLLM 的原生选项；维护者为 vLLM 社区，文档沿用 slime 命名并区分中英文文档目录。README 未给出本产品的具体安装命令，需参考外部快速入门指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Megatron 训练与 vLLM rollout 经 Ray object-store 或共享存储（straw）传输数据
- 通过自定义生成函数与沙箱接口支持 multi-agent、全异步、编码 agent RL 等工作流
- 保留 Megatron 与 vLLM 原生参数面，支持 PD 分离、Delta Weight Sync 与外置 rollout 引擎
- 继承 slime 的模型支持：Qwen 系列、DeepSeek V3 系列、Llama 3

## 适用场景

- 为数学、代码、搜索类任务搭建 RL 后训练流程
- 训练长程 agent 与工具调用工作流
- 在 vLLM 生态内运行 slime 风格的训练范式

## 场景标签

`强化学习` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Vime** is an LLM training framework for RL scaling, built on slime. It keeps slime's training stack and data-gener
> L28: The vLLM community horizontally supports many LLM post-training frameworks, including (in alphabetical order) NeMo 

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vime 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 512 --> 531
    line [513, 514, 515, 516, 517, 518, 519, 521, 522, 523, 526, 530, 530]
```

2026-12-03 513 → 2027-01-02 530（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9bf6cac6c389` · [字段定义](../../DATASET.md)*
