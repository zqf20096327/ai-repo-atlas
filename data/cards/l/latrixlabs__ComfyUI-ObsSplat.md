# latrixlabs/ComfyUI-ObsSplat

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/latrixlabs/ComfyUI-ObsSplat) · [官网](https://docs.latrixlabs.com/obssplat/features/web-studio-and-comfyui) · 个人维护

**给 ComfyUI 用户的 ObsSplat 视频超分/插帧自定义节点包**

为 ComfyUI 封装 ObsSplat（20.21M 参数的连续时空视频超分辨率模型）的 custom nodes：提供加载（含 LoRA、权重自动下载与 SHA-256 校验）、×2–×8 空间超分与 ×1–×8 插帧、恒定显存流式推理、VRAM 感知自动分块、ROI 局部放大及光流稳定节点。支持 Linux/Windows 与 ComfyUI Portable，Triton 缺失时回退到 Pure PyTorch CUDA 后端；长视频/4K-8K 需改用核心库的流式 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时支持 ×2/×4/×6/×8 空间超分与 ×1–×8 帧插帧
- 20 帧滑动窗口使峰值显存与视频长度无关，自动分块
- Triton 不可用时自动回退 Pure PyTorch CUDA 后端
- 权重自动下载（77.2 MiB safetensors，SHA-256 校验）与零开销 LoRA 合并

## 适用场景

- 在 ComfyUI 中对视频做 2-8 倍超分辨率放大
- 为低帧率视频补帧提升流畅度
- 低显存环境下对局部区域做高倍放大
- 配合 VideoHelperSuite 等工作流做放大后稳定处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Native ComfyUI custom nodes for **ObsSplat** — a lightweight 20.21M-parameter continuous space-time video super-reso
> L5: Works on **Linux and Windows** (including ComfyUI Portable), with **Triton 3.6 / 3.7 / 3.8**, `triton-windows`, or *

## 星数曲线

```mermaid
xychart-beta
    title "latrixlabs/ComfyUI-ObsSplat 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-26"]
    y-axis "stars" 3 --> 8
    line [4, 5, 7, 7]
```

2026-12-19 4 → 2026-12-26 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ef2a88932582` · [字段定义](../../DATASET.md)*
