# modelscope/twinkle

⭐ 283 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/modelscope/twinkle) · 组织维护 · 中文 README

**轻量客户端-服务器 LLM 训练框架，兼容 Tinker API**

ModelScope 团队的模型训练框架，将训练逻辑封装为标准化 API，支持 torchrun 本地执行与 Ray 集群分布式训练，后端可选 Transformers 或 Megatron。提供训练与推理一体化能力，覆盖 SFT、LoRA、DPO、GRPO/PPO 强化学习、GKD 蒸馏等训练类型，并通过 Tinker 兼容 API 接入 ModelScope 上的 serverless 训练服务。支持多租户共享同一基座模型部署并行训练多个 LoRA，checkpoint 自动推送至 ModelScope 或 HuggingFace。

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

- 三种运行模式：torchrun / Ray / HTTP，后端 Transformers / Megatron
- 兼容 Tinker API，可经 Tinker client 或原生 client 访问训练服务
- LoRA Pool 多租户架构：多租户共享单基座部署并行训练、完全隔离
- 异步 RL 流水线：采样与训练并行，权重同步管线衔接

## 适用场景

- 在自有 GPU/NPU 上微调 Qwen、DeepSeek、GLM 等开源模型
- 通过 ModelScope serverless 端点以 API 方式发起训练
- 为多个租户提供共享基座模型的 LoRA 训练服务
- 运行 GRPO/PPO 等强化学习与 GKD 蒸馏训练流程

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L13: Twinkle✨ is a lightweight, client-server training framework engineered
> L18: abstraction, Twinkle✨ serves as a robust backend and gateway to enable serverless Training-as-a-Service (TaaS).
> L19: It offers interfaces that constitute a _superset_ of Tinker APIs,

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/twinkle 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 269 --> 285
    line [270, 271, 272, 273, 274, 275, 276, 277, 279, 280, 284, 284]
```

2026-12-03 270 → 2027-01-02 284（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `208423463a7f` · [字段定义](../../DATASET.md)*
