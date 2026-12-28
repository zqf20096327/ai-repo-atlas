# thalismind/comfyui-pixel-art-nodes

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/thalismind/comfyui-pixel-art-nodes) · [官网](https://huggingface.co/ThalisAI/solstice-80m-pixel-art) · 个人维护

**为 ComfyUI 生成 32px 像素画精灵的节点包**

ComfyUI 自定义节点包，接入 Solstice 62M 或 Nyx Image 36M 模型，生成原生 32×32 透明像素精灵，无需 VAE 或 KSampler。节点覆盖 tileset 采样、区域网格、outpaint、提示词混合、调色板、局部重绘、装备换装、待机/行走动画、表情表、敌人配色分层等；包含精灵清理节点。包装会自动下载模型并可加载 LoRA。ONNX 推理需另装 onnxruntime 或 onnxruntime-gpu（≥1.18）。安装支持 ComfyUI Manager、comfy-cli 或手动 git clone。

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

- 生成原生 32×32 透明像素精灵，无需 VAE 或 KSampler
- 节点覆盖 tileset、区域网格、outpaint、动画、表情表、敌人配色分层
- Solstice 以 1-2 GB GPU 显存运行，LoRA 可在 4 GB 显卡上训练
- 模板浏览器提供带内嵌工作流的示例 PNG

## 适用场景

- 为游戏生成像素风格的角色与怪物精灵
- 为游戏地图绘制 16 块无缝地形 tileset
- 把涂鸦草图转成干净的像素精灵
- 给一个精灵生成待机与行走动画帧并导出 GIF

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L12: Generate native 32×32 transparent pixel-art sprites in ComfyUI with Solstice 62M or Nyx Image 36M. No VAE or KSampl
> L47: - **Tileset:** the **Pixel Art Tileset Sampler** draws 16 terrain tiles from two material names, with the Solstice 

## 星数曲线

```mermaid
xychart-beta
    title "thalismind/comfyui-pixel-art-nodes 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1 --> 28
    line [3, 4, 12, 23, 25, 26]
```

2026-12-16 3 → 2026-12-28 26（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fe100eca90d2` · [字段定义](../../DATASET.md)*
