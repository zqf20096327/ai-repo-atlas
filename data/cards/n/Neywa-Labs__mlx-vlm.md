# Neywa-Labs/mlx-vlm

⭐ 5,983 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Neywa-Labs/mlx-vlm) · [官网](https://neywa-labs.github.io/mlx-vlm/) · 组织维护

**在 Mac 上本地运行与微调视觉语言模型的工具包**

基于 Apple 的 MLX 框架构建的 Python 包，用于在 Apple Silicon Mac 上对视觉语言模型（VLM）进行推理和微调，输入支持文本、图像、视频与音频。提供 CLI（mlx_vlm.generate）、本地服务器、Python API 与 Gradio 聊天 UI；支持 Hugging Face 模型到 MLX 的转换与量化（RTN/AWQ）、训练任务管理，以及投机解码（dflash/eagle3/mtp 三类 drafter）。基础安装依赖 pip；Linux/WSL2 上可选 CUDA 12 后端。仓库另附带可加载进编码 agent 的 skills 包。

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

- CLI、本地服务器与 Python API 三种推理入口，支持文本/图像/视频/音频输入
- Hugging Face 模型转换与量化（bits/group size、RTN/AWQ、混合配比）
- 投机解码：dflash/eagle3/mtp 三类 drafter 与 bundled native heads
- 训练任务管理与技能包（skills/）供 Claude Code、Codex、Gemini 使用

## 适用场景

- 在 Mac 上本地运行多模态模型做文本/图像/音频生成
- 将 Hugging Face 上的 VLM 转换为 MLX 量化格式
- 在 Apple Silicon 上微调视觉语言模型
- 调试本地多模态推理服务器的各端点

## 场景标签

`多模态` `微调` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Run and fine-tune multimodal models on Apple Silicon. Text, images, video, and audio in — any out. Built on MLX.
> L89: pip install -U mlx-vlm
> L124: This repo ships an agent-skills bundle under `skills/` for common MLX-VLM workflows — usage, conversion, developme

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-vlm 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5806 --> 5998
    line [5822, 5832, 5836, 5840, 5845, 5846, 5848, 5853, 5859, 5861, 5862, 5865, 5900, 5915, 5928, 5935, 5940, 5945, 5947, 5951, 5956, 5957, 5964, 5971, 5976, 5982, 5982]
```

2026-11-08 5,822 → 2026-12-08 5,982（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5a0750bb7b59` · [字段定义](../../DATASET.md)*
