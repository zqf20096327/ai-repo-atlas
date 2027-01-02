# Kiteretsu77/CodecOPSD

⭐ 250 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Kiteretsu77/CodecOPSD) · [官网](https://kiteretsu77.github.io/CodecOPSD_website/) · 组织维护

**为 MiniMax-H3/MAGI-2 视频图像生成剪除冗余条件 token 的加速 LoRA**

基于 H.264 运动与残差识别参考帧中的冗余条件 token，通过在线策略蒸馏训练 LoRA，使模型在丢弃约 65–90% 条件 token 的情况下保持生成质量并加速去噪。提供推理与训练代码、Gradio demo、ComfyUI 节点及 Hugging Face 模型与 Space。标准推理要求 80 GB NVIDIA GPU；另提供面向 12–32 GB 消费级 GPU 的边缘优化路径，支持 Windows 上的 ComfyUI 节点。安装使用 conda + git clone 源码，依赖固定版本的 transformers 与 imageio-ffmpeg。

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

- H.264 运动与残差驱动的 codec token 剪枝 + LoRA 蒸馏
- 提供 MiniMax-H3 Ref2VA、H3-Image 与 MAGI-2 的推理及训练代码
- Gradio demo 一行命令运行，提供 Hugging Face Space 在线演示
- 提供 ComfyUI 节点与示例工作流，支持 Windows

## 适用场景

- 在消费级 GPU 上以参考图片/视频生成 5 秒 480p 视频
- 为 H3/MAGI-2 工作流加速去噪并降低显存占用
- 在 ComfyUI 中搭建带 token 剪枝的参考生图/生视频流程

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L16: We introduce **CodecOPSD** for faster generation with **MAGI-2**,
> L18: We use H.264 motion and residuals to identify redundant reference tokens, then train a LoRA to match the full model
> L200: ```bash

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e49cd9639b5c` · [字段定义](../../DATASET.md)*
