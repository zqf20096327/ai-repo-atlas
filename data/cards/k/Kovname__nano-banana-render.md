# Kovname/nano-banana-render

⭐ 117 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Kovname/nano-banana-render) · [官网](https://nanode.tech/) · 组织维护

**Blender 云端 AI 渲染插件：生成图像/视频与 AI 贴图**

以 Blender 原生渲染引擎和编辑面板形式运行的插件，将 Blender 的 blockout、Mist 深度图、Eevee 草稿、手绘光照遮罩和动画引导转换为 AI 生成图像与视频。渲染走云端，宣称零本地 VRAM 占用；支持 Nano Banana 3 图像模型（最高 8K、原生 RGBA 透明通道、AI 网格贴图、inpainting）与 Gemini Omni 1.2 Flash 视频（720p、4–10 秒、带音频）。计费采用 Google 登录后赠送的 100 初始积分，或使用个人 Google API Key（BYOK）绕过积分。兼容 Blender 4.5–5.2，GPL-3.0 许可。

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

- Blender 原生渲染引擎面板，结果保留在场景、Render History 与 Video Sequencer 中
- Nano Banana 3：最高 8192px 输出、原生 RGBA 透明背景、直接放大与抠像
- Gemini Omni 1.2 Flash：720p 视频生成（4–10s，16:9/9:16，同步音频）
- AI Texturing：多角度正交相机向 3D 网格投影 PBR/风格化纹理

## 适用场景

- 把 Eevee 草稿或深度图转换为成品级渲染图
- 从 Blender 动画生成带同步音频的短视频
- 在 Blender 内做 inpainting、抠像、放大与 AI 贴图
- 笔记本电脑等无高端本地 GPU 的环境下渲染

## 场景标签

`视频生成` `图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L22: Nanode turns Blender blockouts, Mist depth maps, Eevee renders, hand-painted lighting masks, and animation guides i
> L65: - **Nano Banana 3 (`gemini-nano-banana-3`) is default** across Nano Banana Render Engine, Nanode AI Editor, and AI 
> L70: - **Unified Video Engine: Gemini Omni 1.2 Flash (`gemini-omni-1.2-flash`)** — camera-guided `720p` video generation

## 星数曲线

```mermaid
xychart-beta
    title "Kovname/nano-banana-render 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 99 --> 119
    line [100, 101, 102, 103, 104, 110, 111, 116, 117, 118, 117, 117]
```

2026-11-26 100 → 2026-12-25 117（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d2d87b26d2bd` · [字段定义](../../DATASET.md)*
