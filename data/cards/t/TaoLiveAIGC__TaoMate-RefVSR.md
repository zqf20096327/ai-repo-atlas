# TaoLiveAIGC/TaoMate-RefVSR

⭐ 200 · Python · 推送 2026-12-17 · [GitHub](https://github.com/TaoLiveAIGC/TaoMate-RefVSR) · [官网](https://taoliveaigc.github.io/TaoMate-RefVSR/) · 组织维护 · 中文 README

**用参考照片把 480p 视频两步超分到 2K 的开源工具**

基于 MiniMax H3-Ref2VA 骨干、在潜空间做 3D 上采样并叠加 RAW 生成器 LoRA 适配器的视频超分辨率项目：以低分辨率草稿视频加参考照片（可选 HD 首帧）为输入，直接输出 2K 分辨率结果，用于恢复文字、序列号、Logo 与材质纹理。提供推理代码、开放权重、CLI 与 ComfyUI 节点/工作流（comfyui 分支），另有 Hugging Face ZeroGPU 在线演示。运行需 Linux、Python 3.10+、NVIDIA GPU 与 FFmpeg；整段视频单次去噪处理，长视频随时长增加显存占用，Windows 支持为实验性。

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

- 参考图引导的两步（2 Euler steps）视频超分，480p 直接到 2K（3×）
- 提供开放权重（adapter + 配对 latent upsampler）与完整推理代码
- 提供 ComfyUI 节点与工作流（comfyui 分支）及 ZeroGPU 在线演示
- 单节点多 GPU 并行（--tp/--ulysses 可按 GPU 数量配置）

## 适用场景

- 电商/直播场景恢复产品文字、序列号与 Logo 的可读性
- 低分辨率拍摄素材结合参考照片放大到 2K 输出
- 在 ComfyUI 中以工作流方式批量处理视频超分

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L86: TaoMate-RefVSR uses optional reference images to guide **two-step video super-resolution directly to 2K**. Instead 
> L122: Use Linux, Python 3.10+, NVIDIA GPUs, and a CUDA-enabled PyTorch installation. Install **FFmpeg and FFprobe** and 

## 星数曲线

```mermaid
xychart-beta
    title "TaoLiveAIGC/TaoMate-RefVSR 星数(近 16 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 216
    line [32, 52, 65, 73, 85, 98, 108, 116, 127, 136, 149, 162, 178, 193, 200, 200]
```

2026-12-17 32 → 2027-01-02 200（+168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f68790bba906` · [字段定义](../../DATASET.md)*
