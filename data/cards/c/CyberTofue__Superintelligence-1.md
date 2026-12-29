# CyberTofue/Superintelligence-1

⭐ 282 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/CyberTofue/Superintelligence-1) · 个人维护

**72.9M 参数小型推理语言模型，面向数学与科学推理**

提供 72.9M 参数的 decoder-only transformer 模型（v1.1.0，20B tokens 训练），架构含 GQA、Sandwich RMSNorm、SwiGLU、滑窗+全局混合注意力与 KV-cache。附带完整训练管线脚本：预训练、SFT（支持 <think> 推理档位）、两轮可验证数学/科学 RL，及 Hugging Face 导出。发布 GGUF 量化权重，可用其 fork 的 llama.cpp 分支运行。README 声明其为 sub-100M 规模的研究模型，非通用百科或 JSON agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 72.9M 参数、20 层、2048 上下文，20B tokens 训练
- SFT 支持 none/low/medium/high 四档推理力度控制
- 提供 SAPO/Dr. GRPO/DAPO 推理 RL 训练脚本与 torchrun 多 GPU DDP
- 发布 F16/Q8_0/Q4_K_M GGUF 权重，配套 llama.cpp 专用分支

## 适用场景

- 复现或研究 sub-100M 规模模型的数学/科学推理训练管线
- 在资源受限设备上运行小型推理模型（GGUF 量化）
- 研究推理力度档位与 RL 后训练效果

## 场景标签

`模型训练` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L16:  Superintelligence 1 is a 72.9M-parameter frontier reasoning language model trained on just 20B tokens . It sets th
> L53: - 72.9M parameter deep-and-thin decoder-only transformer (20 layers, d_model 512, 8Q/2KV GQA, 2048 context)

## 星数曲线

```mermaid
xychart-beta
    title "CyberTofue/Superintelligence-1 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 110 --> 297
    line [125, 282, 282]
```

2026-12-27 125 → 2026-12-29 282（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `975a43109e84` · [字段定义](../../DATASET.md)*
