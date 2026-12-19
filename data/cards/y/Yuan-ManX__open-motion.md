# Yuan-ManX/open-motion

⭐ 275 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Yuan-ManX/open-motion) · [官网](https://yuan-manx.github.io/open-motion/) · 个人维护 · 中文 README

**开源 AI 动效编辑器：用描述生成可逐帧编辑的动画**

OpenMotion 是一个开源 AI 动效编辑器：输入文字描述后，Motion Agent 将请求分解为图层与动画步骤，用户可在画布上接手调整图层、时间轴与缓动曲线。提供模板、Motion DNA 动效迁移、Smart Timeline 时长与缓动建议、Shader Studio CSS 效果层，以及 Motion Lab 九个可调参数的动画研究案例。导出支持 HTML/CSS/React/Framer/JSON/Lottie 及 MP4/WebM/GIF 渲染。本地运行需 Node.js 22.12+ 与 npm；接入模型需自配 .env 的 provider 设置；视频渲染需本机 Chrome/Chromium 与 FFmpeg。内置 Mock agent 无需 API key 即可体验预设命令。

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

- Motion Agent 将文字描述分解为图层与动画步骤并给出可执行计划
- 画布/曲线编辑器/多轨时间轴对生成结果逐层接手编辑
- 导出 HTML/CSS/React/Framer/JSON/Lottie，渲染 MP4/WebM/GIF
- Motion DNA 支持跨图层比较并迁移 timing/easing/transform

## 适用场景

- 为产品落地页生成并手工微调动效
- 为应用导出 JSON 或 Lottie 动画
- 制作片头、演示或循环动画并渲染为视频
- 将成套动效打包为可复用的 motion skill

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L4:  An open-source, AI-native motion editor. Describe a scene, then take control of every layer and keyframe.
> L17: The **Motion Agent** breaks the request into layers and animation steps. Follow the plan in chat, then take over on

## 星数曲线

```mermaid
xychart-beta
    title "Yuan-ManX/open-motion 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 155 --> 284
    line [165, 177, 188, 197, 206, 216, 224, 226, 237, 243, 249, 258, 260, 262, 263, 265, 266, 268, 271, 273, 274, 274]
```

2026-11-20 165 → 2026-12-19 274（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `abac41481ed8` · [字段定义](../../DATASET.md)*
