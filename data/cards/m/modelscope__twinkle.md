# modelscope/twinkle

⭐ 275 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/modelscope/twinkle) · 组织维护 · 中文 README

**面向训练开发者的轻量客户端-服务器训练框架**

以模块化、高内聚接口封装训练逻辑的 client-server 训练框架：本地可用 torchrun 运行，跨集群可用 Ray，另提供 HTTP 服务模式。后端支持 Transformers/Megatron，教程覆盖 FSDP/LoRA/DPO/GRPO/PPO/GKD 等训练类型。其 API 为 Tinker API 的超集，可经 Tinker 客户端或原生客户端访问 ModelScope 上的服务端训练（TaaS）。支持多租户共享同一基础模型部署并行训练多个 LoRA，检查点默认推送至 ModelScope 或 HuggingFace 私有仓库。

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

- 三种运行模式：torchrun / Ray / HTTP
- 兼容 Tinker API，提供 Python SDK 与 HTTP 服务（twinkle-auto / twinkle-server）
- 多租户 LoRA 训练：N 个租户共享同一基础模型部署并行训练
- 硬件环境覆盖 Nvidia GPU、华为昇腾 NPU、PPU 与部分 CPU 组件

## 适用场景

- 在自己的 GPU 上做 FSDP/LoRA 微调或 RL 训练
- 通过 API 访问 ModelScope 上的无服务器训练服务
- 在共享基础模型上为多个租户并行训练 LoRA
- 用 Megatron 后端做 pp/tp/cp 与 MoE 训练

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L13: Twinkle✨ is a lightweight, client-server training framework engineered
> L18: abstraction, Twinkle✨ serves as a robust backend and gateway to enable serverless Training-as-a-Service (TaaS).
> L24: 🚀 Multiple Runtime Modes : torchrun / Ray / HTTP.

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/twinkle 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 266 --> 276
    line [267, 268, 269, 270, 269, 270, 271, 272, 273, 274, 275, 275]
```

2026-11-20 267 → 2026-12-19 275（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e0059108b6de` · [字段定义](../../DATASET.md)*
