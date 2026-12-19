# Caistro-Labs/poros

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Caistro-Labs/poros) · [官网](https://caistrolabs.com) · 组织维护

**流式 LoRA 微调引擎：显存放不下的模型也能训**

Poros 将 4-bit 量化冻结基座留在系统内存（或 SSD），按块把层流式搬上 GPU 训练 LoRA 适配器，从而微调超出显存/统一内存的模型。支持 Linux + NVIDIA GPU 与 Apple silicon Mac，内置 SFT/DPO（含 IPO、KTO、ORPO、SimPO）目标，poros export 输出合并模型供 vLLM/TGI 使用；另提供 poros agents 的 JSON 接口供编码代理驱动。限制：单 GPU、仅 LoRA，暂不支持多卡与全量微调，Windows 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基座驻留系统内存、按层块流式过 GPU 的训练机制
- 24 GB RTX 4090 上训练 Qwen2.5-72B（4-bit），8 GB 4060 上训练 Qwen3-30B-A3B（MoE）
- 流式与驻留训练产出经 torch.equal 校验一致的适配器，poros prove 可本机验证
- poros agents 提供 JSON 输出与版本化 schema 供 Claude Code/Codex 调用

## 适用场景

- 在单张消费级显卡上微调超出显存的密集与 MoE 模型
- 在 16 GB Apple silicon Mac 上训练 72B 级模型
- 让编码代理通过 JSON 命令驱动微调任务
- 导出合并模型部署到 vLLM/TGI

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Poros fine-tunes models that don't fit in your GPU's memory. The frozen 4-bit base waits in system RAM and streams t
> L28: `poros machine` says whether this machine is ready to train. Chats train with SFT and preference pairs with DPO (IP

## 星数曲线

```mermaid
xychart-beta
    title "Caistro-Labs/poros 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19"]
    y-axis "stars" 4 --> 33
    line [6, 15, 23, 25, 30, 31, 31]
```

2026-11-26 6 → 2026-12-19 31（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e517e7b278e` · [字段定义](../../DATASET.md)*
