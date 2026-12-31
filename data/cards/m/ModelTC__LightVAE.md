# ModelTC/LightVAE

⭐ 58 · Python · 推送 2026-11-25 · [GitHub](https://github.com/ModelTC/LightVAE) · [官网](https://arxiv.org/abs/2610.14726) · 组织维护

**视频 VAE 解码器压缩库：为 Wan/H3 提供快速解码**

对预训练视频自编码器做加速压缩的模型仓库：提供 Wan2.1/Wan2.2 的低秩压缩解码器（Pro/Lite 两档）与 MiniMax-H3 的独立剪枝编解码器，保持与原始潜变量接口兼容。仓库提供重建示例、解码器基准测试脚本（infer.py/benchmark.py）、HuggingFace 预训练权重下载和 ComfyUI 的 H3 专用节点（无需安装本 Python 包）。附训练指南与独立训练包；支持流式推理优化路径与可选 Triton 融合内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pro（时间维低秩压缩）与 Lite（块剪枝）两档压缩解码器
- 压缩组件与原始组件可互换配对，Wan 保留原编码器
- ComfyUI 的 Load H3 LightVAE 节点复用原生 VAE，免装包
- 提供 PSNR 与吞吐基准脚本及 ConvRot-INT8 量化解码器

## 适用场景

- 加速 Wan2.1/Wan2.2 视频生成的 VAE 解码环节
- 在 ComfyUI 中用 Lite 组件替换 H3 的编码/解码器
- 对比原始与压缩解码器的吞吐和重建质量
- 训练自定义的压缩视频自编码器

## 场景标签

`视频生成` `模型量化` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L11: **LightVAE** accelerates pretrained video autoencoders while preserving their original latent interfaces.
> L17: This repository provides reconstruction examples, decoder benchmarks and H3 ComfyUI workflows. For video generation
> L54: The **Load H3 LightVAE** node reuses ComfyUI’s native H3 VAE. No LightVAE package installation, TLR or custom Trito

## 星数曲线

```mermaid
xychart-beta
    title "ModelTC/LightVAE 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 45 --> 60
    line [46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 58, 59, 58, 58]
```

2026-12-01 46 → 2026-12-31 58（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1186bad48c3f` · [字段定义](../../DATASET.md)*
