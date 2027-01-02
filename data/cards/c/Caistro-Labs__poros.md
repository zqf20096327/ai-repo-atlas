# Caistro-Labs/poros

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Caistro-Labs/poros) · [官网](https://caistrolabs.com) · 组织维护

**单卡 LoRA 微调工具：训练超出显存的大模型并支持多模态**

以 Python 包（pip install poros-train）与 CLI 提供的 LoRA 微调运行时：4-bit 冻结底模驻留系统内存或 SSD，按层块流式经过 GPU 训练适配器，支持 SFT/DPO/IPO/KTO/ORPO/SimPO 目标，导出 merged 模型或适配器。覆盖文本大模型与 Whisper、MusicGen、FLUX.1、Wan 2.1 等语音/音乐/图像/视频模型。面向使用 Linux+NVIDIA GPU 或 Apple silicon Mac 的训练者，另提供 poros agents JSON 接口供编码 agent 驱动。限制：单 GPU、仅 LoRA、不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4-bit 底模驻留 RAM/SSD、按层块流式过 GPU 的 LoRA 训练
- 支持 Qwen2.5-72B 等超过单卡显存的模型训练（README 给出各配置峰值数据）
- poros media 训练 Whisper、MusicGen、FLUX.1、Wan 2.1 等语音/音乐/图像/视频 LoRA
- poros agents 提供 JSON 输出与 schema 供 Claude Code、Codex 等 agent 调用

## 适用场景

- 在 24 GB 单卡上对超过显存容量的开源大模型做 LoRA 微调
- 在 Apple silicon Mac 上从外置 SSD 流式训练模型
- 用自己的录音/图片/视频片段训练多模态 LoRA 适配器
- 让编码 agent 通过 JSON 接口发起并监控训练任务

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Poros fine-tunes models that don't fit in your GPU's memory. The frozen 4-bit base waits in system RAM and streams t
> L29: `poros machine` says whether this machine is ready to train. Chats train with SFT and preference pairs with DPO (IP
> L117: - **One GPU, LoRA.** Multi-GPU and full fine-tuning are not supported yet.

## 星数曲线

```mermaid
xychart-beta
    title "Caistro-Labs/poros 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-23", "2027-01-02"]
    y-axis "stars" 4 --> 34
    line [6, 15, 23, 25, 30, 31, 32, 32]
```

2026-12-04 6 → 2027-01-02 32（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8450de8af045` · [字段定义](../../DATASET.md)*
