# Kiteretsu77/CodecOPSD

⭐ 218 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Kiteretsu77/CodecOPSD) · [官网](https://kiteretsu77.github.io/CodecOPSD_website/) · 个人维护

**视频生成模型的条件 token 剪枝与自蒸馏加速库**

CodecOPSD 针对序列式生成器（MiniMax-H3 Ref2VA、MiniMax-H3-Image 等）用视频编解码器剪除冗余条件 token，再通过在线策略自蒸馏训练小型 LoRA；README 给出在 MiniMax-H3 Ref2VA 上平均剪除 70% 条件 token、 denoising 提速的数字，并提供推理脚本、Gradio demo、ComfyUI 节点示例与面向 12-32 GB 消费级 GPU 的 INT8/FP8 优化路径。需 Linux x86_64、Python 3.12、NVIDIA GPU（完整版 80 GB+），权重约 212 GB。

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

- 用视频 codec 剪枝条件 token，配合 on-policy 自蒸馏 LoRA
- 支持消费级 GPU（12-32 GB）运行 480p 视频，含 INT8/FP8 内核与 CPU offload
- 提供 ComfyUI 集成示例（仅需替换两个节点）
- 提供 CLI 推理（可自定义分辨率、帧数、采样器、剪枝阈值）与 Gradio demo

## 适用场景

- 用多张参考图/参考视频生成视频时减少推理耗时
- 在消费级显卡上跑 MiniMax-H3 Ref2VA 视频/图像生成
- 在 ComfyUI 工作流中接入剪枝加速的参考生成节点

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3:  On-Policy Codec Distillation for Efficient All-in-One Video Generation
> L13: We propose **CodecOPSD** to prune the redundant condition tokens with a video codec, and we train a small LoRA on t
> L97: Linux x86_64, Python 3.12, and an NVIDIA GPU with 80 GB or more (141 GB or more keeps every model on the GPU). On a

## 星数曲线

```mermaid
xychart-beta
    title "Kiteretsu77/CodecOPSD 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 40 --> 225
    line [55, 64, 85, 110, 144, 152, 176, 181, 194, 210]
```

2026-12-05 55 → 2026-12-16 210（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9a1a68e78612` · [字段定义](../../DATASET.md)*
