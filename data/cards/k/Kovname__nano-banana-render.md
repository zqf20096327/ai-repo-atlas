# Kovname/nano-banana-render

⭐ 116 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Kovname/nano-banana-render) · [官网](https://nanode.tech/) · 组织维护

**Blender 云端 AI 渲染引擎插件：零本地 VRAM 生成图像与视频**

一个开源（GPL-3.0）的 Blender 4.5–5.2 插件，将深度图、Eevee 草稿、手绘遮罩与动画引导转为 AI 图像和视频，作为原生渲染引擎与编辑器面板运行于 Blender 内。核心模型为 gemini-nano-banana-3（1K–8K、原生 RGBA alpha、放大/抠图/网格贴图）与 gemini-omni-1.2-flash（720p 视频）。云端渲染，无需本地 VRAM；新账号获 100 免费额度，或使用个人 Google API Key（BYOK）绕过额度。安装与鉴权细节在外部文档中维护。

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

- Nano Banana 3 支持 1K–8K 输出与原生 RGBA alpha 透明背景
- Gemini Omni 1.2 Flash 生成 720p（4s–10s）带同步音频的视频
- AI Texturing 从多角度正交相机投影 PBR/风格化纹理到 3D 网格
- 云端渲染零本地 VRAM，支持 100 免费额度或 BYOK 模式

## 适用场景

- 在 Blender 内把深度图或 Eevee 草稿转成写实渲染图
- 笔记本/Mac 等无高显存设备上做 3D AI 渲染出图
- 生成带透明背景的 8K 产品图或视频序列
- 为 3D 模型一键投影 AI 纹理

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L22: Nanode turns Blender blockouts, Mist depth maps, Eevee renders, hand-painted lighting masks, and animation guides i
> L59: - **Nano Banana 3 (`gemini-nano-banana-3`) is default** across Nano Banana Render Engine, Nanode AI Editor, and AI 

## 星数曲线

```mermaid
xychart-beta
    title "Kovname/nano-banana-render 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 98 --> 117
    line [99, 100, 101, 102, 103, 104, 110, 111, 116]
```

2026-11-19 99 → 2026-12-18 116（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `147646ddab14` · [字段定义](../../DATASET.md)*
