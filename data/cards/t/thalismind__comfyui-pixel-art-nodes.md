# thalismind/comfyui-pixel-art-nodes

⭐ 31 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/thalismind/comfyui-pixel-art-nodes) · [官网](https://huggingface.co/ThalisAI/solstice-80m-pixel-art) · 组织维护

**ComfyUI 像素画节点包：生成 32×32 透明精灵图**

为 ComfyUI 提供接入 Solstice 62M 与 Nyx Image 36M 像素画模型的节点集：直接输出原生 32×32 透明背景精灵图，无需 VAE 或 KSampler。支持加载 LoRA、绘制 16 块 Wang 地形瓦片集、区域网格逐格出图、外扩、提示词混合、调色板吸附、局部重绘、闲时/行走动画帧生成及 GIF 导出等。安装途径包括 ComfyUI Manager、comfy-cli 或手动克隆；ONNX 路径需另装 onnxruntime。装备替换等编辑能力存在明确局限说明。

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

- 生成原生 32×32 透明像素精灵，无需 VAE 或 KSampler
- 节点覆盖瓦片集、区域网格、外扩、重绘、动画帧与 GIF 导出
- 支持 LoRA 加载与多文本编码器（Prism 60M / T5Gemma-2b fp8）及 ONNX int8 运行
- 示例工作流内置于 ComfyUI 模板浏览器，模型由节点包自动下载

## 适用场景

- 为游戏生成像素风角色与道具精灵图
- 绘制 16 块地形瓦片集用于游戏地图
- 将手绘涂鸦转成干净的 32×32 像素精灵
- 为角色生成闲时或行走动画的透明 GIF

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: Generate native 32×32 transparent pixel-art sprites in ComfyUI with Solstice 62M or Nyx Image 36M. No VAE or KSampl
> L17: ## Install
> L50: - **Tileset:** the **Pixel Art Tileset Sampler** draws 16 terrain tiles from two material names, with the Solstice 

## 星数曲线

```mermaid
xychart-beta
    title "thalismind/comfyui-pixel-art-nodes 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1 --> 33
    line [3, 4, 12, 23, 25, 26, 30, 31, 31]
```

2026-12-16 3 → 2027-01-02 31（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a686922c7a27` · [字段定义](../../DATASET.md)*
