# Neywa-Labs/mlx-vlm

⭐ 6,016 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Neywa-Labs/mlx-vlm) · [官网](https://neywa-labs.github.io/mlx-vlm/) · 组织维护

**在 Mac 上运行与微调视觉语言模型的推理工具包**

基于 Apple Silicon 的 MLX 框架构建的包，用于视觉语言模型（VLM）的本地推理与微调：支持文本、图像、视频、音频输入，提供 CLI 生成命令、本地服务器端点（chat/responses/messages/audio/metrics 等）、模型转换与量化（RTN/AWQ）、训练运行管理，以及思考预算控制和推测解码（DFlash/EAGLE3/MTP 三类 drafter）。Python 3.10+ 通过 pip 安装，另提供 Gradio 聊天 UI 的可选依赖和面向编码 agent 的 skills 包；MIT 许可，macOS/Apple Silicon 为主，另支持 Linux/WSL2 上的 CUDA 12 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 VLM 的本地推理、微调、转换与量化（RTN/AWQ）
- CLI 与本地服务器端点（chat/responses/messages/audio/metrics）
- 推测解码支持 dflash/eagle3/mtp 三类 drafter 及 4-bit drafter 转换
- 提供可装载到 Claude Code/Codex/Gemini 的 agent skills 包

## 适用场景

- 在 Mac 本地运行多模态模型做文本/图像/音频生成
- 将 Hugging Face 模型转换为 MLX 格式并量化
- 在本地微调视觉语言模型
- 为编码 agent 安装 mlx-vlm 工作流技能

## 场景标签

`多模态` `微调` `模型量化` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3: Any input. Any output. All local. Runs locally on your Mac. Install with pip install -U mlx-vlm or try it in Nativ.
> L5:  Run and fine-tune multimodal models on Apple Silicon. Text, images, video, and audio in — any out. Built on MLX.
> L126: This repo ships an agent-skills bundle under `skills/` for common MLX-VLM workflows — usage, conversion, developme

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-vlm 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 5837 --> 6032
    line [5853, 5859, 5861, 5862, 5865, 5900, 5915, 5928, 5935, 5940, 5945, 5947, 5951, 5956, 5957, 5964, 5971, 5976, 5982, 5983, 5996, 5998, 6003, 6010, 6012, 6016]
```

2026-11-17 5,853 → 2026-12-16 6,016（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b4589c6bf062` · [字段定义](../../DATASET.md)*
