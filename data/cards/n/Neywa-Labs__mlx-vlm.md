# Neywa-Labs/mlx-vlm

⭐ 6,025 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Neywa-Labs/mlx-vlm) · [官网](https://neywa-labs.github.io/mlx-vlm/) · 组织维护

**在 Mac（Apple Silicon）上本地运行与微调视觉语言模型的包**

基于 Apple MLX 的视觉语言模型推理与微调工具，支持文本、图像、视频、音频输入的模型（如 Qwen-VL、MiniCPM-V、Granite Vision、DeepSeek-OCR 等）在 Mac 本地运行。提供 CLI（mlx_vlm.generate/chat）、本地 server（含 chat/responses/messages/audio/image/cache/metrics 端点）、Hugging Face 模型转换与量化（RTN/AWQ）、训练任务管理，以及推测解码（DFlash/EAGLE3/MTP 等 drafter）。MIT 许可，pip 安装，另附带供 Claude Code 等编程 agent 加载的 skills 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与本地 server 两种推理入口，支持文本/图像/音频输入与图像生成
- Hugging Face 模型转 MLX 及量化（bits/group size、RTN/AWQ、混合配方）
- 推测解码支持 dflash/eagle3/mtp 三类 drafter 家族
- 附带 agent skills 包，供 Claude Code/Codex/Gemini 加载项目约定

## 适用场景

- 在 Mac 上本地运行多模态模型做图像理解与文本生成
- 将 Hugging Face 上的 VLM 转换并量化后本地部署
- 微调视觉语言模型并跟踪训练任务
- 为编程 agent 配置 mlx-vlm 工作流技能

## 场景标签

`多模态` `微调` `模型量化` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3: Any input. Any output. All local. Runs locally on your Mac. Install with pip install -U mlx-vlm or try it in Nativ.
> L5:  Run and fine-tune multimodal models on Apple Silicon. Text, images, video, and audio in — any out. Built on MLX.
> L131: |`server-inference`|Run and debug the local server across the models, chat, responses, messages, audio, image, cac

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-vlm 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5843 --> 6035
    line [5859, 5861, 5862, 5865, 5900, 5915, 5928, 5935, 5940, 5945, 5947, 5951, 5956, 5957, 5964, 5971, 5976, 5982, 5983, 5996, 5998, 6003, 6010, 6012, 6016, 6019]
```

2026-11-18 5,859 → 2026-12-17 6,019（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1ce0a379f8f9` · [字段定义](../../DATASET.md)*
