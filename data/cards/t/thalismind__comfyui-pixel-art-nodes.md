# thalismind/comfyui-pixel-art-nodes

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/thalismind/comfyui-pixel-art-nodes) · [官网](https://huggingface.co/ThalisAI/solstice-80m-pixel-art) · 个人维护

**为游戏开发者生成 32px 像素画精灵的 ComfyUI 节点包**

ComfyUI 自定义节点包，配套 Solstice 62M（及 Nyx Image 36M）模型，直接输出原生 32×32 透明像素精灵，无需 VAE 或 KSampler。节点覆盖 tileset 采样（16 块 Wang tiles）、区域网格分块提示、外扩、提示词插值、调色板（PICO-8/Game Boy/参考图）、局部重绘与装备替换、4-8 帧待机与行走循环、多视角与表情表、敌人配色分级。模型占用 1-2 GB 显存；ONNX 路径需另装 onnxruntime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 32×32 透明像素精灵生成，无需 VAE/KSampler
- tileset（sheet/compose）、region grid、outpaint、prompt blend 等游戏资产节点
- 装备替换、待机/行走循环动画、多视角与八表情表情表
- 模型占用 1-2 GB 显存，LoRA 可在 4 GB 卡上训练

## 适用场景

- 为游戏项目批量生成角色精灵与地形 tileset
- 为已有精灵生成待机与行走动画 GIF
- 为怪物生成普通/精英/Boss 配色分级变体
- game jam 快速产出整套素材包

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L12: Generate native 32×32 transparent pixel-art sprites in ComfyUI with Solstice 62M or Nyx Image 36M. No VAE or KSampl
> L14: Solstice runs in 1 to 2 GB of GPU memory with a Solstice Prism text encoder, and its LoRAs can be trained on a 4 GB

## 星数曲线

```mermaid
xychart-beta
    title "thalismind/comfyui-pixel-art-nodes 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1 --> 25
    line [3, 4, 12, 23, 23]
```

2026-12-16 3 → 2026-12-26 23（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c9212f9562d0` · [字段定义](../../DATASET.md)*
