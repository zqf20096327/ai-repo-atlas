# Yuan-ManX/open-motion

⭐ 279 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Yuan-ManX/open-motion) · [官网](https://yuan-manx.github.io/open-motion/) · 个人维护 · 中文 README

**AI 原生动效编辑器：Agent 起草，逐帧精调动画与 3D 标题**

开源的 AI 原生动效编辑器，面向动态文字、数据故事与 3D 标题的动画制作。关键机制是 Agent 对话起草与人工精调结合：用户在设置中接入模型，用自然语言生成或调整图层、关键帧与相机路径，并通过 Review/Run plan 流程在执行前检查步骤；内置 Mock agent 处理预设请求，本地重定时与混剪无需 API key。支持导入 GLB 网格，导出 MP4/WebM/GIF、独立 HTML，以及 CSS/React/Framer/Lottie/JSON 等 UI 动效格式。本地运行需 Node.js 22.12+ 与 npm，离线视频渲染需 Chrome/Chromium 与 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 对话起草动画，人工精调图层、关键帧与相机
- 本地重定时与混剪无需 API key，内置 Mock agent 处理预设请求
- 导出 MP4/WebM/GIF、独立 HTML 及 CSS/React/Framer/Lottie/JSON
- 支持 GLB 网格导入与相机关键帧、光照调节

## 适用场景

- 用一句话为 20 个圆环生成分层错开的动画节奏
- 把可编辑分镜渲染成短片并逐帧对比修改前后
- 为 UI 动效导出 CSS/React/Lottie 并在目标播放器中核对
- 离线浏览器中回放、对比 reduced-motion 并添加帧备注

## 场景标签

 · 领域:创意工具/动效设计

## 证据(README 行号)

> L4:  An open-source, AI-native motion editor for animated type, data stories and 3D titles. Draft with the Agent, then f
> L85: - **AI generation** — Connect a model in **Settings** for custom scenes and open-ended edits. The built-in Mock age

## 星数曲线

```mermaid
xychart-beta
    title "Yuan-ManX/open-motion 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 189 --> 287
    line [197, 206, 216, 224, 226, 237, 243, 249, 258, 260, 262, 263, 265, 266, 268, 271, 273, 274, 275, 277, 278, 279]
```

2026-11-24 197 → 2026-12-23 279（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `54b838db797c` · [字段定义](../../DATASET.md)*
