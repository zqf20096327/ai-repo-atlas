# FangZhangTNS/Qwen3.8-Flash-Next-REAP-Pruned-Abliterated-EN-Writing-RP-V2

⭐ 4 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/FangZhangTNS/Qwen3.8-Flash-Next-REAP-Pruned-Abliterated-EN-Writing-RP-V2) · 个人维护 · 中文 README

**面向本地英文创作与角色扮演的 Qwen3.8-Flash-Next 剪枝量化 GGUF 模型**

对 Qwen3.8-Flash-Next（512 专家 MoE）做零训练 REAP 剪枝（每层专家降至 256/192）并移除编码与非英语专家，叠加 abliterated 修补与混合精度量化，产出 4 个 GGUF 档位供 llama.cpp/LM Studio/koboldcpp/Strata 等运行时直接加载。校准语料按创作 35%/角色扮演 30%/世界知识 20%/逻辑推理 15% 配比，面向 32-48 GB 内存的消费级 PC 提供 0 磁盘溢出的 3/4-bit 推理档位与硬件选型表、速度基准与 SHA-256 校验值。编码能力被有意剪除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 512→256/192 专家零训练 REAP 剪枝，专家段存储缩减 50%-62.5%
- 提供 4 个 GGUF 档位，按 32G+8G 至 64G+16G 硬件组合给出 0 磁盘溢出选型表
- 内嵌 Qwen3.8 聊天模板与 35 个英语 Super Experts 白名单，262K 上下文与可选 mmproj 视觉投影
- 附带 5 模型 140 题盲评 Elo 与消费级 PC 速度基准

## 适用场景

- 在 32-48 GB 内存的家用 PC 上本地运行英文创作/角色扮演模型
- 在 SillyTavern 中加载剪枝量化模型进行角色扮演
- 按自身 RAM/VRAM 组合选择 0 磁盘溢出的量化档位

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: Built for local **English creative writing and roleplay** (SillyTavern / LM Studio / koboldcpp / `llama.cpp` / Strat
> L9: Calibrated exclusively on English corpora balanced across **Creative Writing (35%) > Roleplay (30%) > World Knowledg

## 星数曲线

```mermaid
xychart-beta
    title "FangZhangTNS/Qwen3.8-Flash-Next-REAP-Pruned-Abliterated-EN-Writing-RP-V2 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `dbe93376f349` · [字段定义](../../DATASET.md)*
