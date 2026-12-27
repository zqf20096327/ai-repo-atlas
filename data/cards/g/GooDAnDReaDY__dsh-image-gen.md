# GooDAnDReaDY/dsh-image-gen

⭐ 18 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/GooDAnDReaDY/dsh-image-gen) · 个人维护 · 中文 README

**DeepSeek Harness 的图像生成与处理插件，可插拔多服务商**

面向 DeepSeek Harness（DSH）的图像生成与视觉处理插件：以可插拔方式接入 FAL、Replicate、OpenAI、ChatGPT Plus、Grok、ComfyUI、SeaDream、Gemini 等图像服务商，提供 remove_background、upscale_image、vectorize_image、blend_images 等工具与风格预设、聊天卡片界面。包含对话内视觉标注编辑器、语义素材库检索、可计费生成前的交互式审批门控、A/B 对比滑块与修订历史、会话素材目录管理等功能，通过 npm 分发并内置应用内自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可插拔多服务商接入：FAL、Replicate、OpenAI、ChatGPT Plus、Grok、ComfyUI、SeaDream、Gemini
- 图像处理工具：remove_background、upscale_image、vectorize_image、blend_images
- 可计费生成前的交互式审批门控（成本预估与确认/取消）
- 对话内视觉标注编辑器、语义素材库检索与回放套件导出

## 适用场景

- 在 DeepSeek Harness 对话中调用多个图像服务商生成图片
- 对话内完成抠图、放大、矢量化、图像混合等处理
- 生成前按预估成本确认，控制支出
- 按会话整理素材库并按语义检索历史图片

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L39:  Comprehensive Visual Generation & Image Processing Suite for DeepSeek Harness
> L19: - **Native Image Studio Workspace Panel (#452)**: Registered persistent right sidebar extension slot `sidebarRightT
> L28: - **Interactive Approval Gate**: Added interactive confirmation gate before billable image generation calls. Config

## 星数曲线

```mermaid
xychart-beta
    title "GooDAnDReaDY/dsh-image-gen 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-13", "2026-12-18", "2026-12-27"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-28 16 → 2026-12-27 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `888fe46f6476` · [字段定义](../../DATASET.md)*
