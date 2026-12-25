# Caistro-Labs/poros

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Caistro-Labs/poros) · [官网](https://caistrolabs.com) · 组织维护

**流式 LoRA 微调引擎：在显存放不下的模型上训练**

面向本地训练场景的 LoRA/QLoRA 微调引擎：冻结的 4-bit 基座权重驻留系统内存（或 SSD），按层块流式经过 GPU，仅训练 LoRA 适配器，从而在单张消费级 GPU 或 Apple silicon Mac 上微调超出显存容量的模型。支持 SFT/DPO/IPO/KTO/ORPO/SimPO 目标，提供 pip 安装、交互式会话、`poros machine` 环境检查、导出合并模型，以及面向编码 agent 的 JSON 输出 CLI（`poros agents`）。限制：仅支持单 GPU、LoRA，不支持多卡与全量微调，不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4-bit 基座驻留系统内存，按层块流式过 GPU 训练 LoRA 适配器
- 内置 SFT、DPO、IPO、KTO、ORPO、SimPO 训练目标
- poros agents 提供带版本化 schema 的 JSON CLI 供编码 agent 调用
- poros media 以同一内存规划器训练音频/图像/视频模型的 LoRA 适配器

## 适用场景

- 在 24 GB 单卡上微调 72B 级模型
- 在 16 GB 统一内存的 Mac 上从外置 SSD 训练大模型
- 让 Claude Code/Codex 等编码 agent 通过 JSON CLI 驱动训练
- 为语音、图像、视频模型训练 LoRA 适配器

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Poros fine-tunes models that don't fit in your GPU's memory. The frozen 4-bit base waits in system RAM and streams t
> L9: - **Bigger than your GPU.** Train Qwen2.5-72B (41.4 GiB in 4-bit) on a 24 GB RTX 4090 at 13.5 GiB VRAM reserved, or 
> L32: Claude Code, Codex and other agents drive Poros through `poros agents`: the same commands with one JSON object on s

## 星数曲线

```mermaid
xychart-beta
    title "Caistro-Labs/poros 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-23", "2026-12-25"]
    y-axis "stars" 4 --> 34
    line [6, 15, 23, 25, 30, 31, 32, 32]
```

2026-11-26 6 → 2026-12-25 32（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6a4c54b31a15` · [字段定义](../../DATASET.md)*
