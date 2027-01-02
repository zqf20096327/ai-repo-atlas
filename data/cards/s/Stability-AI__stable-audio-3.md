# Stability-AI/stable-audio-3

⭐ 1,001 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Stability-AI/stable-audio-3) · 组织维护

**面向开发者的文本生成音频/音乐推理与微调平台**

Stable Audio 3 提供音频生成模型的推理与 LoRA 微调能力，包含 text-to-audio、audio-to-audio 编辑、inpainting/continuation 三种推理模式，基于 SAME 自编码器（立体声 44.1 kHz）。模型分 Small（433M，CPU 可运行）、Medium（1.4B，需 CUDA 与 Flash Attention 2）、Large（仅 API，本仓库不支持）。提供 Python API、stable-audio CLI 与 Gradio 网页界面；Medium 默认安装 CUDA 12.6 版 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种推理模式：text-to-audio、audio-to-audio、inpainting/continuation
- Small 模型 433M 参数，CPU 即可运行，最长生成 120 秒
- 支持 LoRA 微调，可堆叠并在运行时调节强度
- 提供 TFLite（跨平台 CPU）、MLX（Apple Silicon）、TensorRT（Linux+NVIDIA）三条优化推理路径

## 适用场景

- 用文字提示生成长达数分钟的音乐或音效
- 对现有录音做风格改写或指定区域重生成
- 在 Apple Silicon 上用纯 MLX 做 LoRA 训练
- 用 CLI 不写 Python 直接生成音频文件

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L38: - ⚡ **Fast, state-of-the-art generation** - Generate minutes of audio in milliseconds
> L9: Stable Audio 3 is the next generation of Stable Audio: a focused, streamlined platform for inference and fine-tuning

## 星数曲线

```mermaid
xychart-beta
    title "Stability-AI/stable-audio-3 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 901 --> 1000
    line [909, 912, 918, 919, 921, 925, 927, 929, 930, 934, 935, 939, 946, 947, 948, 949, 953, 956, 957, 963, 964, 965, 966, 982, 992, 992]
```

2026-12-03 909 → 2027-01-02 992（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-26 · 置信度 mid · 依据 README sha `e1adfb4c28d4` · [字段定义](../../DATASET.md)*
