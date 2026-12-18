# TaoLiveAIGC/TaoMate-RefVSR

⭐ 52 · Python · 推送 2026-12-17 · [GitHub](https://github.com/TaoLiveAIGC/TaoMate-RefVSR) · [官网](https://taoliveaigc.github.io/TaoMate-RefVSR/) · 组织维护 · 中文 README

**参考图引导的视频超分辨率：480p 草稿两步升到 2K**

TaoLiveAIGC 团队（淘宝天猫集团）发布的开源视频超分辨率工具：在 MiniMax H3 Ref2VA 骨干上加 LoRA 适配器与配对 3D latent upsampler，整段输入不做窗口切分，在 2 个 Euler 步内完成 480p→2K 直接上采样，支持参考照片恢复文字、序列号、logo 与材质纹理。提供推理 CLI、ComfyUI 节点/工作流（comfyui 分支）、Hugging Face ZeroGPU 在线演示与公开权重（适配器约 3.86 GB，全新下载基础模型约 144 GB）。限制：需 NVIDIA GPU 与 CUDA，长片段显存随整段时长增长，Windows 为实验性支持，不含训练代码与数据。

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

- 2 Euler 步内直接 480p→2K（3×）上采样，全片段整段处理、不切窗
- 可重复的 --ref 参考图与可选 --hd-reference 高清开场帧引导
- 提供 ComfyUI 节点与工作流（comfyui 分支）及 Hugging Face ZeroGPU 在线试用
- 输出保留源音频（AAC 重编码）、固定 24 fps 采样

## 适用场景

- 把选定的 480p 草稿片段用参考照片恢复出清晰的商品刻字与标签
- 视频创作迭代中用低分辨率草稿试错，避免反复生成高分辨率视频
- 在 ComfyUI 中接入参考图引导的视频放大节点工作流

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L72: TaoMate-RefVSR uses optional reference images to guide **two-step video super-resolution directly to 2K**. Instead 
> L108: Use Linux, Python 3.10+, NVIDIA GPUs, and a CUDA-enabled PyTorch installation. Install **FFmpeg and FFprobe** and 
> L74: A learned 3D latent upsampler restores spatial resolution directly in latent space, followed by a RAW generator LoR

## 星数曲线

```mermaid
xychart-beta
    title "TaoLiveAIGC/TaoMate-RefVSR 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 30 --> 54
    line [32, 52]
```

2026-12-17 32 → 2026-12-18 52（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `da2f7635942e` · [字段定义](../../DATASET.md)*
