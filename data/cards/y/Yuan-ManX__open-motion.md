# Yuan-ManX/open-motion

⭐ 279 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Yuan-ManX/open-motion) · [官网](https://yuan-manx.github.io/open-motion/) · 个人维护 · 中文 README

**给设计师/开发者的 AI 原生动效编辑器：描述场景生成可编辑动画时间线**

开源的 AI 原生动效编辑器：用户输入自然语言描述，Motion Agent 将请求拆解为图层与动画步骤并生成计划，用户随后可在画布、图层栈、多轨时间线与曲线编辑器中逐帧接管调整。提供模板、Motion DNA（跨图层迁移运动）、Smart Timeline（时长与缓动建议）、Shader Studio 等机制；支持导出 CSS/React/Framer/JSON/Lottie、渲染 MP4/WebM/GIF、打包为可复用动效 skill。本地运行需 Node.js 22.12+ 与 npm，视频渲染依赖 Chrome/Chromium 与 FFmpeg，连接模型需自配 provider 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Motion Agent 将自然语言拆解为图层与动画步骤，生成可编辑时间线
- 支持导出 HTML/CSS/React/Framer/JSON/Lottie，渲染 MP4/WebM/GIF
- Motion DNA 可跨图层比较并迁移时序、缓动与变换
- 内置 Mock agent 无需 API key 即可体验预设命令

## 适用场景

- 为产品落地页生成并微调动效，导出 CSS 或 React
- 为应用制作动画并导出 Lottie/JSON 在目标播放器验证
- 制作片头、演示或循环动画并渲染为视频
- 将一套动效节奏打包为可复用的 motion skill

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L4:  An open-source, AI-native motion editor. Describe a scene, then take control of every layer and keyframe.
> L17: The **Motion Agent** breaks the request into layers and animation steps. Follow the plan in chat, then take over on
> L60:  Run the editor locally · Node.js 22.12+ and npm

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d29b690f6598` · [字段定义](../../DATASET.md)*
