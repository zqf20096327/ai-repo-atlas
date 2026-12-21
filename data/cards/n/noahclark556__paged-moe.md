# noahclark556/paged-moe

⭐ 24 · Python · AGPL-3.0 · 推送 2026-11-24 · [GitHub](https://github.com/noahclark556/paged-moe) · [官网](https://pagedmoe.com) · 个人维护

**在 Mac 上运行和微调超出内存的 MoE 大模型**

面向 Apple Silicon Mac 的 MoE 推理与训练引擎：常驻骨干留在内存，路由专家按需从 SSD 分页读入；支持运行 mlx-community safetensors 检查点（与全驻留输出位一致）、内置 bench 基准、以及 LoRA 微调（SFT/DPO/ORPO/GRPO 等方法），适配器可导出为 PEFT 格式。以 clone 安装提供，v0.4.0 为 pre-release，API 在 v1.0 前可能变动；另提供 Global Agent、Paged Trainer 等 Mac 应用封装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 专家从 SSD 按需分页读取，常驻内存仅保留骨干
- 支持 LoRA 微调超出 RAM 的 MoE 检查点（SFT/CPT/ORPO/DPO/SimPO/CPO/KTO/GRPO）
- 提供 paged-moe bench 基准与 paged-moe convert 格式转换
- Agent 多轮对话复用已预填充 token，后续轮次启动亚秒级

## 适用场景

- 在 48GB MacBook 上运行数百 GB 的 MoE 模型做本地编码代理
- 在自己的 Mac 上对超大 MoE 模型做 LoRA 微调
- 在不同配置的 Mac 间复现和对比推理基准

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L29: the weights. PagedMoE keeps the always-on backbone in memory and pages the
> L31: checkpoints you already have (plain mlx-community safetensors), same mlx-lm
> L191: **Training.** `pagedmoe.train` fine-tunes MoE checkpoints with LoRA,

## 星数曲线

```mermaid
xychart-beta
    title "noahclark556/paged-moe 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-30", "2026-12-21"]
    y-axis "stars" 20 --> 25
    line [21, 23, 24, 24]
```

2026-11-22 21 → 2026-12-21 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b83e1bc6c529` · [字段定义](../../DATASET.md)*
