# Neywa-Labs/mlx-vlm

⭐ 6,025 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Neywa-Labs/mlx-vlm) · [官网](https://neywa-labs.github.io/mlx-vlm/) · 组织维护

**在 Mac（Apple Silicon）本地运行与微调视觉语言模型的工具包**

基于 MLX 框架的包，用于在 Mac 上对多模态模型做推理与微调，输入支持文本、图像、视频、音频。提供 CLI（mlx_vlm.generate/chat）、本地服务器（含 chat/responses/messages 等端点）、模型转换与量化、训练运行管理，以及投机解码（DFlash/eagle3/MTP 等 drafter 家族）。安装方式为 pip，Linux/WSL2 可配 CUDA 12 后端；Gradio 聊天界面需额外安装 [ui] 依赖。面向在本地运行多模态模型的开发者。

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

- CLI 与本地服务器两种推理方式，支持文本/图像/视频/音频输入
- Hugging Face 模型转换为 MLX 格式并量化（RTN/AWQ、混合精度）
- 投机解码支持 DFlash/DFlash2/DSpark/eagle3/MTP 等 drafter
- 内置 agent-skills 包（9 个技能），可装入 Claude Code 等编码代理

## 适用场景

- 在 Apple Silicon Mac 上本地运行多模态模型做推理
- 对视觉语言模型进行量化转换以降低资源占用
- 在 Mac 上微调多模态模型
- 通过本地服务器接口把多模态模型接入应用

## 场景标签

`多模态` `微调` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Run and fine-tune multimodal models on Apple Silicon. Text, images, video, and audio in — any out. Built on MLX.
> L88: The easiest way to get started is to install the `mlx-vlm` package using pip:
> L131: |`server-inference`|Run and debug the local server across the models, chat, responses, messages, audio, image, cac

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-vlm 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5845 --> 6041
    line [5861, 5862, 5865, 5900, 5915, 5928, 5935, 5940, 5945, 5947, 5951, 5956, 5957, 5964, 5971, 5976, 5982, 5983, 5996, 5998, 6003, 6010, 6012, 6016, 6019, 6025]
```

2026-11-19 5,861 → 2026-12-18 6,025（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `42608c55a2c8` · [字段定义](../../DATASET.md)*
