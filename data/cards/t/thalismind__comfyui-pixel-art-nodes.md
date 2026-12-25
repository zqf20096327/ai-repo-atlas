# thalismind/comfyui-pixel-art-nodes

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/thalismind/comfyui-pixel-art-nodes) · [官网](https://huggingface.co/ThalisAI/solstice-80m-pixel-art) · 组织维护

**ComfyUI 像素画节点包：生成 32×32 透明像素精灵与 tileset**

为 ComfyUI 提供的定制节点集合，配合 Solstice 62M / Nyx Image 36M 模型在 ComfyUI 内生成原生 32×32 透明像素画精灵，无需 VAE 或 KSampler。节点覆盖 tileset 采样、区域网格、outpaint、双提示插值、调色板约束、局部重绘、装备更换、待机/行走动画、四向转身、敌人配色分级，并可从主题生成整套游戏素材导出为 atlas 与清单 JSON。安装途径包括 ComfyUI Manager、comfy-cli 与手动克隆；ONNX 支持需另装 onnxruntime。Solstice 在 Prism 文本编码器下运行占 1-2 GB GPU 显存，LoRA 训练可在 4 GB 显卡上进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成原生 32×32 透明像素精灵，无需 VAE 或 KSampler
- 支持 LoRA 加载、调色板（PICO-8/Game Boy/Lospec/参考图）约束
- tileset 采样、区域网格、outpaint、局部重绘与动画帧生成等节点集
- Solstice 运行占 1-2 GB GPU 显存，LoRA 可在 4 GB 显卡训练

## 适用场景

- 为游戏项目生成像素风角色精灵与地形 tileset
- 游戏 jam 中从主题一次性生成整套素材包
- 把手绘涂鸦转成干净的 32×32 像素精灵
- 为已有精灵生成待机/行走动画并导出 GIF

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L10: Generate native 32×32 transparent pixel-art sprites in ComfyUI with Solstice 62M or Nyx Image 36M. No VAE or KSampl
> L16: - **ComfyUI Manager:** search for **Pixel Art Nodes** (publisher `thalisai`) and install it. The pack is listed in 
> L27: For ONNX, also install **one** of `onnxruntime` (CPU) or `onnxruntime-gpu` (NVIDIA CUDA), version 1.18 or newer (th

## 星数曲线

```mermaid
xychart-beta
    title "thalismind/comfyui-pixel-art-nodes 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 25
    line [3, 4, 12, 23]
```

2026-12-16 3 → 2026-12-25 23（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4e54b9d7cf2d` · [字段定义](../../DATASET.md)*
