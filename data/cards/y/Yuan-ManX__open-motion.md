# Yuan-ManX/open-motion

⭐ 282 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Yuan-ManX/open-motion) · [官网](https://yuan-manx.github.io/open-motion/) · 个人维护 · 中文 README

**开源 AI 原生动效编辑器：提示词生成动画，逐帧手工微调**

面向动效设计师与开发者的开源动画编辑器，覆盖动效文字、数据故事与 3D 标题。工作流为 Agent 对话生成草稿后，用户在图层、关键帧、时间线与 3D 相机层面手动微调。支持从代码片段、着色器、现有项目或成品序列起步；导出 MP4/WebM/GIF、独立 HTML，以及面向 UI 动效的 CSS/React/Framer/JSON/Lottie。基础重定时与混排无需 API key，自定义场景生成需在设置中连接模型；离线渲染需 Chrome/Chromium 与 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 对话生成 20+ 图层合成，可保存/复用节奏预设
- 3D 舞台支持相机关键帧、灯光与兼容 GLB 网格导入
- 导出 CSS/React/Framer/JSON/Lottie 供 UI 动效落地
- 离线审阅 HTML（含视频、音频、帧备注）与 reduced-motion 对比

## 适用场景

- 用一个提示词让 20 个圆环从中错峰展开动画
- 把故事板重拍成带相机路径的短片并逐帧对比
- 把代码片段转成带行号的动画场景
- 导出 Lottie/React 在目标播放器中验证 UI 动效

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L4:  An open-source, AI-native motion editor for animated type, data stories and 3D titles. Draft with the Agent, then f
> L76: You can retime **Orbit** and remix **Phase** locally **without an API key**. The editor starts in English. Use the 
> L80: Download the source and unzip it, or clone the repository. From the project root, run `npm ci` and then `npm run de

## 星数曲线

```mermaid
xychart-beta
    title "Yuan-ManX/open-motion 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 210 --> 288
    line [216, 224, 226, 237, 243, 249, 258, 260, 262, 263, 265, 266, 268, 271, 273, 274, 275, 277, 278, 279, 282, 282]
```

2026-11-26 216 → 2026-12-25 282（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fbfd24aad442` · [字段定义](../../DATASET.md)*
