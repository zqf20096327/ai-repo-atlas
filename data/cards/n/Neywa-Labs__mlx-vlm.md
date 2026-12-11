# Neywa-Labs/mlx-vlm

⭐ 5,996 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Neywa-Labs/mlx-vlm) · [官网](https://neywa-labs.github.io/mlx-vlm/) · 组织维护

**在 Apple Silicon Mac 上本地推理与微调视觉语言模型的 Python 包**

MLX-VLM 是基于 MLX 框架的包，用于在 Mac（Apple Silicon）上运行和微调多模态模型，输入覆盖文本、图像、视频、音频。提供 CLI 生成与本地 server（chat/messages/audio/image 等端点）、Hugging Face 模型转 MLX 与量化、训练任务管理与基准测试；支持思考预算控制与多种投机解码 drafter（dflash/eagle3/mtp）。默认面向 Apple Silicon，另提供 Linux/WSL2 下 CUDA 12 后端安装路径；Gradio 聊天界面需额外依赖。还附带 agent-skills 供编程代理加载项目约定。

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

- CLI 与本地 server 推理，覆盖文本/图像/音频输入与图像生成
- Hugging Face 模型转 MLX 并量化（RTN/AWQ、混合精度配方）
- 投机解码支持 dflash、eagle3、mtp 三类 drafter
- 附带 skills/ 目录的 agent-skills 包，可装入 Claude Code、Codex、Gemini

## 适用场景

- 在 Mac 上本地运行多模态模型生成文本或图像
- 将 Hugging Face 模型转换为量化 MLX 格式
- 在本地微调视觉语言模型并跟踪训练过程
- 为编程代理配置 MLX-VLM 工作流技能

## 场景标签

`推理引擎` `微调` `模型量化` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Run and fine-tune multimodal models on Apple Silicon. Text, images, video, and audio in — any out. Built on MLX.
> L85: ## Installation
> L131: |`convert-quantize`|Convert and quantize Hugging Face models to MLX (`mlx_vlm.convert`) — bits/group size, quant m

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-vlm 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5825 --> 6011
    line [5840, 5845, 5846, 5848, 5853, 5859, 5861, 5862, 5865, 5900, 5915, 5928, 5935, 5940, 5945, 5947, 5951, 5956, 5957, 5964, 5971, 5976, 5982, 5983, 5996, 5996]
```

2026-11-12 5,840 → 2026-12-11 5,996（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `978d243fb946` · [字段定义](../../DATASET.md)*
