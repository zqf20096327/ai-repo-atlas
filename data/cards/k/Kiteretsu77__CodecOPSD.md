# Kiteretsu77/CodecOPSD

⭐ 64 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/Kiteretsu77/CodecOPSD) · [官网](https://kiteretsu77.github.io/CodecOPSD_website/) · 个人维护

**视频/图像生成的条件 token 剪枝与自蒸馏加速方法及代码**

CodecOPSD 针对 MiniMax-H3 Ref2VA 与 MiniMax-H3-Image 等序列式生成器，用视频编解码器在 DiT 前剪除冗余条件 token，并通过 on-policy 自蒸馏训练小 LoRA；宣称平均剪掉 70% 条件 token、去噪最高 8.4 倍加速。提供推理与训练代码、Gradio demo、ComfyUI 两个自定义节点及消费级 GPU（12–32 GB）优化路径。完整模型运行要求 NVIDIA 80 GB 以上 GPU，消费级路径针对 RTX 3090/4090/5090。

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

- 用视频 codec 剪除条件 token + on-policy 自蒸馏训练 LoRA
- 提供 Gradio demo、CLI 推理脚本与 ComfyUI 两节点示例工作流
- 面向消费级 GPU（12–32 GB）的 INT8/FP8 与显存计划优化
- 支持 H3-Ref2VA 视频与 H3-Image 参考图生成两条管线

## 适用场景

- 在参考图/参考视频条件下生成视频或图像并降低去噪耗时
- 在 12–32 GB 显存的 RTX 显卡上跑 480p 参考到视频生成
- 在 ComfyUI 中以示例工作流运行带 codec 剪枝的 H3 Ref2VA
- 复现或扩展 LoRA 自蒸馏训练（训练代码待发布）

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L13: We propose **CodecOPSD** to prune the redundant condition tokens with a video codec, and we train a small LoRA on t
> L118: **Video:** MiniMax-H3 $\color{#4493F8}{\textsf{Ref2VA}}$ (reference-to-video generation) with
> L171: ## ComfyUI ComfyUI logo

## 星数曲线

```mermaid
xychart-beta
    title "Kiteretsu77/CodecOPSD 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 54 --> 65
    line [55, 64]
```

2026-12-05 55 → 2026-12-06 64（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cb96055ac2ea` · [字段定义](../../DATASET.md)*
