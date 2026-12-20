# vslinx/ComfyUI-vslinx-nodes

⭐ 27 · Python · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/vslinx/ComfyUI-vslinx-nodes) · 个人维护

**为 ComfyUI 工作流提供图像加载、预览与流程控制节点的插件包**

一组 ComfyUI 自定义节点：多选对话框批量/列表加载图片、自动加载 output 文件夹最新生成图、网格与节点内全屏预览、暂停工作流手动筛选图片继续执行、按遮罩包围盒合成图像、复古调色板像素画转换、用放大模型按任意倍率（0.1–8.0）放大、分批 VAE 解码以降低峰值显存。另有布尔 AND/OR/取反、按布尔或节点状态旁路/静音下游节点、单线打包最多 5 个值的管道节点、分组书签跳转，以及修复自定义节点 combo 类型不匹配的全局设置。通过 ComfyUI-Manager 或 git clone 到 custom_nodes 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多选加载图片为批量或列表，支持加载最新生成图并自动刷新
- 分批 VAE Decode/Tiled 解码以降低峰值 VRAM
- 布尔运算与 bypass/mute 状态传播节点，用于工作流分支控制
- 所有模型/LoRA 加载器悬停预览，支持 safetensors/ckpt/pt/gguf

## 适用场景

- 搭建 Stable Diffusion 工作流时批量挑选与筛选生成图片
- 显存受限时用分批 VAE 解码降低峰值占用
- 用放大模型按任意目标倍率放大图像
- 整理复杂工作流的连线与分支逻辑

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI-vslinx-nodes
> L2: Custom ComfyUI nodes to streamline workflows: load multiple images via a multi-select dialog as a batch or list, or 
> L4: ## How to Install

## 星数曲线

```mermaid
xychart-beta
    title "vslinx/ComfyUI-vslinx-nodes 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-04", "2026-12-12", "2026-12-20"]
    y-axis "stars" 26 --> 29
    line [27, 28, 27, 27]
```

2026-11-21 27 → 2026-12-20 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d3c2c8af55bb` · [字段定义](../../DATASET.md)*
