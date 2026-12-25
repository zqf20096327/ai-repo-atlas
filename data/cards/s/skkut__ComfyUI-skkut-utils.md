# skkut/ComfyUI-skkut-utils

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/skkut/ComfyUI-skkut-utils) · 个人维护

**ComfyUI 实用节点合集：样式选择、深色模式、任务计时等**

将多个小型 ComfyUI 自定义节点收进单仓库，一次安装全部可用。包含自动深色模式（跟随 OS 主题）、任务执行计时浮窗、带工作流元数据的压缩 WebP 保存、多来源图片加载、分辨率/长宽比计算器、可空输入的缩放节点、随工作流持久化的文本预览，以及覆盖 2000+ 风格库的可视化风格选择器。支持浏览器版与 ComfyUI Desktop（Windows/macOS/Linux），MIT 许可，无需构建步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2000+ 风格的可视化 Style Selector，支持多选、批量与自定义风格
- 保存压缩 WebP 并嵌入 prompt/workflow 元数据，拖回图片可恢复工作流
- Auto Dark Mode 自动跟随操作系统明暗主题
- 提供 20 组长宽比预设与兆像素目标的分辨率计算节点

## 适用场景

- 为 ComfyUI 工作流快速挑选并组合提示词风格
- 保存生成图片时同时保留可恢复的工作流信息
- 让 ComfyUI 界面主题随系统自动切换
- 按目标兆像素精确设定 Empty Latent Image 尺寸

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **ComfyUI-skkut-utils** is a single-repo collection of small, practical utilities for ComfyUI. Instead of maintainin
> L25: Compatible with ComfyUI in the browser and the ComfyUI Desktop app, on Windows, macOS and Linux. MIT-licensed.

## 星数曲线

```mermaid
xychart-beta
    title "skkut/ComfyUI-skkut-utils 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-20 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `0be151607b64` · [字段定义](../../DATASET.md)*
