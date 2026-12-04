# Neywa-Labs/mlx-vlm

⭐ 5,964 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Neywa-Labs/mlx-vlm) · [官网](https://neywa-labs.github.io/mlx-vlm/) · 组织维护

**在 Mac（Apple Silicon）上本地推理与微调多模态模型**

基于 Apple MLX 的视觉语言模型推理与微调包：提供 CLI（mlx_vlm.generate/chat）、本地 OpenAI 风格 server（chat/responses/messages/audio/image/cache/metrics 端点）、Python API 与 Gradio 聊天 UI（需额外安装 [ui] 依赖）。支持 Hugging Face 模型转换与量化（bits/group size、RTN/AWQ），并提供训练运行管理。除 macOS/Apple Silicon 外，可配合 CUDA 12 后端在 Linux 与 WSL2 运行。附带 skills/ 目录的 agent 技能包，可装入 Claude Code、Codex、Gemini 等编码代理辅助开发。以 MIT 许可发布在 PyPI。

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

- CLI、本地 server、Python API 三种推理入口，覆盖文本/图像/音频输入
- Hugging Face 模型转换量化（mlx_vlm.convert，RTN/AWQ）与训练运行管理
- 投机解码支持 dflash/eagle3/mtp 三类 drafter 并支持多种官方 checkpoint
- 附 agent-skills 包，可安装到 Claude Code/Codex/Gemini 等编码代理

## 适用场景

- 在 Apple Silicon Mac 上本地运行视觉语言模型生成结果
- 将 Hugging Face 多模态模型转换为 MLX 量化版本
- 通过本地 server 把多模态模型暴露为 API 端点
- 用 CLI 做推理调试、基准测试与微调实验

## 场景标签

`多模态` `微调` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Any input. Any output. All local. Runs locally on your Mac. Install with pip install -U mlx-vlm or try it in Nativ.
> L5:  Run and fine-tune multimodal models on Apple Silicon. Text, images, video, and audio in — any out. Built on MLX.
> L127: |`server-inference`|Run and debug the local server across the models, chat, responses, messages, audio, image, cac

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-vlm 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 5808 --> 5978
    line [5822, 5832, 5836, 5840, 5845, 5846, 5848, 5853, 5859, 5861, 5862, 5865, 5900, 5915, 5928, 5935, 5940, 5945, 5947, 5951, 5956, 5957, 5964]
```

2026-11-08 5,822 → 2026-12-04 5,964（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `80e2fb92b12b` · [字段定义](../../DATASET.md)*
