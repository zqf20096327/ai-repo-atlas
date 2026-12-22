# modelscope/twinkle

⭐ 276 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/modelscope/twinkle) · 组织维护 · 中文 README

**给开发者提供客户端-服务端架构的大模型训练框架**

轻量级 client-server 训练框架，将训练逻辑封装为标准化 API：支持 torchrun 本地执行与 Ray 集群分布式训练，后端可选 Transformers 或 Megatron，提供 Tinker API 兼容的超集接口，可通过 Tinker client 或原生 Twinkle client 访问训练服务。训练类型覆盖 FSDP/LoRA/DPO/GRPO/PPO/GKD 等。ModelScope 上提供基于该框架的训练服务（当前 base 模型为 Qwen3.8-27B）。支持多租户共享同一 base 模型部署并行训练多个 LoRA。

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

- 三种运行模式：torchrun / Ray / HTTP，后端支持 Transformers / Megatron
- 接口为 Tinker API 的超集，向后兼容 Tinker client 接入
- 多租户训练：共享一个 base 模型部署并行训练多个 LoRA
- 覆盖 FSDP/DPO/GRPO/PPO/GKD 等训练类型教程

## 适用场景

- 在自己的 GPU 上用 torchrun 或 Ray 微调 Qwen/DeepSeek 等开源模型
- 通过 Tinker 兼容 API 访问 ModelScope 的 serverless 训练服务
- 多个租户在共享 base 模型上并行训练各自的 LoRA
- 搭建企业级 Training-as-a-Service 训练后端

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L13: Twinkle✨ is a lightweight, client-server training framework engineered
> L18: abstraction, Twinkle✨ serves as a robust backend and gateway to enable serverless Training-as-a-Service (TaaS).
> L24: 🚀 Multiple Runtime Modes : torchrun / Ray / HTTP.

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/twinkle 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 268 --> 277
    line [269, 270, 269, 270, 271, 272, 273, 274, 275, 276, 276]
```

2026-11-23 269 → 2026-12-22 276（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c83b14fd1ab8` · [字段定义](../../DATASET.md)*
