# Kiteretsu77/CodecOPSD

⭐ 242 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/Kiteretsu77/CodecOPSD) · [官网](https://kiteretsu77.github.io/CodecOPSD_website/) · 个人维护

**视频生成模型的条件 token 剪枝与 LoRA 蒸馏加速工具包**

CodecOPSD 是针对 MiniMax-H3 Ref2VA、MiniMax-H3-Image 等序列式生成器的推理加速实现：用视频编解码器剪除冗余条件 token，再通过 on-policy 自蒸馏训练小 LoRA 补偿质量。README 报告在 Ref2VA 上平均剪除 70% 条件 token、去噪提速 1.9x，并提供一行式推理命令、Gradio demo、ComfyUI 双节点接入与 12–32 GB 消费级 GPU 的优化路径。需 Linux/Windows、Python 3.12、NVIDIA GPU 与较大磁盘空间，模型权重首次启动时下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用视频 codec 剪枝条件 token + on-policy 自蒸馏训练 LoRA
- Ref2VA 平均剪 70% token，去噪 1.9x，极端设置达 8.4x
- 支持 12–32 GB 消费级 GPU（RTX 3090/4090/5090 等），含 INT8/FP8 内核与 CPU offload
- 提供 Gradio demo、CLI 推理与 ComfyUI 两个自定义节点

## 适用场景

- 在参考图/视频驱动下生成视频或图像时缩短去噪时间
- 在消费级显卡上运行 480p 参考生视频
- 在 ComfyUI 工作流中加入 codec 剪枝节点

## 场景标签

`视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L18: We propose **CodecOPSD** to prune the redundant condition tokens with a video codec, and we train a small LoRA on t
> L21: On average, CodecOPSD drops $\color{#4493F8}{\boldsymbol{\mathsf{70}}}$ \% of the condition tokens on MiniMax-H3 Re
> L129: python app.py ref2va

## 星数曲线

```mermaid
xychart-beta
    title "Kiteretsu77/CodecOPSD 星数(近 22 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 37 --> 260
    line [55, 64, 85, 110, 144, 152, 176, 181, 194, 210, 218, 224, 225, 226, 228, 234, 235, 236, 239, 240, 242, 242]
```

2026-12-05 55 → 2026-12-29 242（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2ee28c365b41` · [字段定义](../../DATASET.md)*
