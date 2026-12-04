# Neywa-Labs/mlx-vlm

⭐ 5,964 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Neywa-Labs/mlx-vlm) · [官网](https://neywa-labs.github.io/mlx-vlm/) · 组织维护

**在 Apple Silicon Mac 上本地推理与微调视觉语言模型的库**

基于 Apple MLX 框架的 Python 包，面向 Mac（Apple Silicon）用户，提供视觉语言模型的加载、推理、量化转换与训练。输入支持文本、图像、视频、音频，输出可通过 CLI（mlx_vlm.generate）、本地服务器（chat/messages/image 等端点）、Gradio UI 或 Python API 获得。支持 thinking budget 控制、投机解码（dflash/eagle3/mtp 三类 drafter），并内置转换 Hugging Face 模型到 MLX 格式的工具。MIT 许可，通过 PyPI 分发，需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、本地服务器、Gradio UI 与 Python API 四种推理方式
- 支持 Hugging Face 模型到 MLX 的转换与量化（RTN/AWQ）
- 投机解码支持 dflash、eagle3、mtp 三类 drafter
- 附带可装入 Claude Code/Codex/Gemini 的 agent skills 包

## 适用场景

- 在 Mac 本地运行多模态模型生成文本/图像结果
- 将 Hugging Face 上的 VLM 转换并量化到 MLX 格式
- 对视觉语言模型进行微调训练并跟踪训练过程
- 通过本地服务器端点对外提供多模态推理服务

## 场景标签

`多模态` `推理引擎` `微调` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L3: Any input. Any output. All local. Runs locally on your Mac. Install with pip install -U mlx-vlm or try it in Nativ.
> L5:  Run and fine-tune multimodal models on Apple Silicon. Text, images, video, and audio in — any out. Built on MLX.
> L105: |`cli-inference`|Run and debug command-line inference (`mlx_vlm.generate`) — text/image/audio inputs and image-gen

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `0955c07110f1` · [字段定义](../../DATASET.md)*
