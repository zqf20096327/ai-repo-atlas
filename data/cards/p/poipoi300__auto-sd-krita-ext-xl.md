# poipoi300/auto-sd-krita-ext-xl

⭐ 36 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/poipoi300/auto-sd-krita-ext-xl) · 个人维护

**Krita 插件：在画布内调用 AUTOMATIC1111 WebUI 生成图像**

Krita 绘图软件的 Stable Diffusion 插件，Fork 自 auto-sd-paint-ext，已不再维护。作者在画布内提供 txt2img、img2img、inpaint、upscale 工作流面板，通过 API 连接 AUTOMATIC1111 WebUI（或 v1.1.2 版本支持 SD.Next），支持 Mikubill ControlNet 模型选择与权重设置、base_size/max_size 尺寸控制、inpaint 快捷图层脚本及生成结果分组图层管理。依赖外部 A1111 后端运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- txt2img、img2img、inpaint、upscale 工作流与 UI
- ControlNet 集成：模型/预处理器选择与权重设置
- base_size/max_size 尺寸系统，适用于所有生成模式
- inpaint 专用图层脚本，快捷键绑定 ctrl+alt+a

## 适用场景

- 在 Krita 画布内直接进行图像生成与重绘
- 对线稿或局部区域做 inpaint 修补
- 借助 ControlNet 控制生成结果的结构

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: > Extension for AUTOMATIC1111's webUI ~~**and** SD.Next~~ with Krita Plugin
> L18: - Optimized workflow (txt2img, img2img, inpaint, upscale) & UI design.

## 星数曲线

```mermaid
xychart-beta
    title "poipoi300/auto-sd-krita-ext-xl 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-28 36 → 2026-12-31 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6e1e7e8a2621` · [字段定义](../../DATASET.md)*
