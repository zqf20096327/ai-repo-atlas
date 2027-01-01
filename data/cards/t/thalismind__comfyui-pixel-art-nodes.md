# thalismind/comfyui-pixel-art-nodes

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/thalismind/comfyui-pixel-art-nodes) · [官网](https://huggingface.co/ThalisAI/solstice-80m-pixel-art) · 个人维护

**ComfyUI 节点包：用 Solstice 模型生成 32×32 像素画精灵**

面向 ComfyUI 的自定义节点集，接入 Solstice 62M 与 Nyx Image 36M 模型，生成原生 32×32 透明背景像素画精灵，无需 VAE 或 KSampler。节点覆盖 16 块地形 tileset 绘制、区域网格采样、外扩、提示词插值、调色板约束、局部重绘、装备替换、闲置/行走动画 GIF、表情表、敌人配色分级等。提供多种安装方式与示例工作流模板。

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

- 生成原生 32×32 透明像素画精灵，无需 VAE 或 KSampler
- Tileset/区域网格/外扩/提示词插值等像素画专用采样节点
- 调色板节点支持预设、#rrggbb 列表或参考图取色
- Idle/Walk 动画生成并导出透明 GIF

## 适用场景

- 为独立游戏生成精灵与地形 tileset 素材
- 为现有精灵做换装、换色与动画帧扩展
- 把涂鸦或抠图转成干净的 32×32 像素精灵
- 为同一角色生成多视角或表情表

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L12: Generate native 32×32 transparent pixel-art sprites in ComfyUI with Solstice 62M or Nyx Image 36M. No VAE or KSampl
> L5: Get the Solstice 62M model on Hugging Face

## 星数曲线

```mermaid
xychart-beta
    title "thalismind/comfyui-pixel-art-nodes 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 33
    line [3, 4, 12, 23, 25, 26, 30, 31, 31]
```

2026-12-16 3 → 2027-01-01 31（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8b9d765c6cd0` · [字段定义](../../DATASET.md)*
