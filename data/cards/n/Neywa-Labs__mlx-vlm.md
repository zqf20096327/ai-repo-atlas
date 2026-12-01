# Neywa-Labs/mlx-vlm

⭐ 5,951 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Neywa-Labs/mlx-vlm) · [官网](https://neywa-labs.github.io/mlx-vlm/) · 组织维护

**Mac（Apple Silicon）本地运行与微调视觉语言模型的 Python 包**

基于 Apple MLX 的 VLM 推理与微调工具，输入支持文本、图像、视频、音频，全部在 Mac 本地运行。提供 CLI（mlx_vlm.generate/chat）、本地服务器（chat/messages/audio/image/cache/metrics 等端点）、模型转换与量化（mlx_vlm.convert，支持 RTN/AWQ/混合量化）、训练任务管理，以及投机解码（dflash/eagle3/mtp 三类 drafter）。另附带可装入编码 agent 的技能包。要求 Python 3.10+ 与 Apple Silicon Mac。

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
- Hugging Face 模型转换与量化（RTN/AWQ、4-bit 等）
- 投机解码支持 dflash、eagle3、mtp 三类 drafter 家族
- thinking 模型支持 thinking budget 与启停控制

## 适用场景

- 在 Mac 上本地跑多模态模型的推理和调试
- 把 HF 上的 VLM 转成量化 MLX 格式后本地部署
- 对 VLM 做本地微调训练并跟踪训练任务
- 给编码 agent 装 skills 来按项目规范使用本工具

## 场景标签

`微调` `模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Run and fine-tune multimodal models on Apple Silicon. Text, images, video, and audio in — any out. Built on MLX.
> L99: This repo ships an agent-skills bundle under `skills/` for common MLX-VLM workflows — usage, conversion, developmen
> L105: |`convert-quantize`|Convert and quantize Hugging Face models to MLX (`mlx_vlm.convert`) — bits/group size, quant m

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-vlm 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 5810 --> 5963
    line [5822, 5832, 5836, 5840, 5845, 5846, 5848, 5853, 5859, 5861, 5862, 5865, 5900, 5915, 5928, 5935, 5940, 5945, 5947, 5951, 5951]
```

2026-11-08 5,822 → 2026-12-01 5,951（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `08790650a6b4` · [字段定义](../../DATASET.md)*
