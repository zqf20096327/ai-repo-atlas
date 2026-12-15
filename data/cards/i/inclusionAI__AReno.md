# inclusionAI/AReno

⭐ 502 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/inclusionAI/AReno) · 组织维护

**单节点运行的 LLM RL 后训练工具包**

AReno 是一个本地 LLM 后训练工具包，覆盖 RL、SFT/DPO 类训练、推理服务与 agentic RL，采用自包含全栈设计，在单节点上集成训练与推理，无需外部训练框架或推理服务器。提供统一 CLI 与 Python Trainer API，支持注册新算法、模型适配器与自定义奖励函数。安装支持源码与 Docker，运行于 NVIDIA GPU、Apple Silicon（MLX）与 Ascend NPU，Windows 经 WSL2 走 CUDA 路径。面向研究人员与开发者，从基础 checkpoint 到训练并部署模型均在单节点完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过统一 CLI 或 Python Trainer API 运行 SFT、DPO、GSPO、GRPO、PPO
- 自包含训练与推理栈，无需独立训练框架、推理服务器或集群启动器
- 支持 NVIDIA GPU、Apple Silicon（MLX）与 Ascend NPU
- 算法、模型适配器、奖励函数与硬件后端均有扩展点

## 适用场景

- 在单节点上对 LLM 做 RL 后训练（GRPO/GSPO/PPO 等）
- 本地执行 SFT/DPO 微调并直接部署服务
- 自定义奖励函数并扩展新算法与硬件后端

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L15: AReno is a local LLM post-training toolkit for RL, SFT/DPO-style training, serving, and agentic RL. It was original
> L17: Built on a **self-contained, full-stack design**, AReno is optimized to extract maximum performance from a single n

## 星数曲线

```mermaid
xychart-beta
    title "inclusionAI/AReno 星数(近 19 点)"
    x-axis ["2026-11-16", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 378 --> 513
    line [389, 390, 401, 408, 418, 423, 424, 426, 431, 432, 433, 435, 443, 448, 456, 468, 493, 502, 502]
```

2026-11-16 389 → 2026-12-15 502（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d3456791554c` · [字段定义](../../DATASET.md)*
