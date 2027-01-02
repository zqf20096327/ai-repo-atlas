# Kiteretsu77/CodecOPSD

⭐ 249 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Kiteretsu77/CodecOPSD) · [官网](https://kiteretsu77.github.io/CodecOPSD_website/) · 组织维护

**面向 MiniMax-H3 视频/图像生成模型的条件 token 剪枝加速工具库**

通过 H.264 运动向量与残差识别参考输入中的冗余条件 token，训练 LoRA 使模型在更少 token 下匹配完整模型输出，提供 Ref2VA 与 H3-Image 两个模型的推理代码及 Ref2VA 的蒸馏训练代码。提供 Gradio demo、ComfyUI 节点（Linux/Windows）与 Python pipeline。完整版要求 80 GB 以上 NVIDIA GPU；另提供面向 12–32 GB 消费级 GPU 的 INT8 优化路径。代码以 Apache 2.0 发布，LoRA 权重遵循 MiniMax H3 Community License。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用 codec 剪枝丢弃冗余参考 token，配合蒸馏 LoRA 加速去噪
- 支持 12–32 GB 消费级 GPU 的 INT8 推理路径（RTX 3090/4090/5090 等）
- 提供 Gradio demo、Python pipeline 与 ComfyUI 节点三种使用方式
- 包含多 GPU 蒸馏训练管线（数据加载、codec 剪枝、LoRA 导出）

## 适用场景

- 从参考图片和视频生成带音频的视频并加速推理
- 在消费级 GPU 上以 480p 运行参考到视频生成
- 在 ComfyUI 工作流中使用 CodecOPSD 加速节点
- 复现或扩展 on-policy 蒸馏训练流程

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L16: We introduce **CodecOPSD** for faster generation with **MiniMax-H3 Ref2VA** and **MiniMax-H3-Image**.
> L18: using fewer tokens. This repository includes inference for both models and fine-tuning code for Ref2VA.
> L149: python app.py ref2va

## 星数曲线

```mermaid
xychart-beta
    title "Kiteretsu77/CodecOPSD 星数(近 25 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36 --> 268
    line [55, 64, 85, 110, 144, 152, 176, 181, 194, 210, 218, 224, 225, 226, 228, 234, 235, 236, 239, 240, 242, 244, 246, 249, 249]
```

2026-12-05 55 → 2027-01-02 249（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e95621a62728` · [字段定义](../../DATASET.md)*
