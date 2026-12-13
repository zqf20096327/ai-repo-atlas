# Yuan-ManX/open-motion

⭐ 268 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Yuan-ManX/open-motion) · [官网](https://yuan-manx.github.io/open-motion/) · 个人维护 · 中文 README

**AI 原生动效设计平台：用自然语言生成可逐帧编辑的动画**

开源的 AI 原生动效设计平台：用户用自然语言向 Motion Agent 下达创意指令，生成可在时间轴上逐帧编辑的图层与关键帧，支持变体探索、Motion DNA 风格迁移、质量检查，并可导出 HTML/CSS/React/Lottie/JSON 或经 Chrome 与 FFmpeg 渲染视频；动效可打包为技能、通过 MCP 接入外部 agent。内置浏览器原生运动引擎与实时画布。需 Node.js 22.5+，内置离线 Mock agent 无需 API key，接入 OpenAI 兼容模型需配置环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Motion Agent 通过自然语言多步生成动效，结果保留在时间轴可编辑、支持检查点回滚
- 浏览器原生运动引擎：实时画布、图层面板、多轨时间轴、shader 与粒子
- 导出 HTML/CSS/React/Framer/Lottie/JSON，或渲染 MP4/WebM/GIF
- 动效可打包为 skill 并通过 MCP 连接外部 agent

## 适用场景

- 为产品页面生成 hero 区、加载态与转场动画
- 用文字、路径、粒子与 shader 构建品牌动效作品
- 前端交付时在浏览器预览并选择代码、动画数据或视频格式
- 把动效方案保存为技能供外部 agent 复用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3:  The open-source, AI-native motion design platform
> L13: “Make the cards feel lighter, bring the headline in half a beat later, and give me a reduced-motion version.” In Op
> L71: To use an OpenAI-compatible model, set `OPENAI_API_KEY` in the environment before starting the app. Set `OPENAI_BAS

## 星数曲线

```mermaid
xychart-beta
    title "Yuan-ManX/open-motion 星数(近 24 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 80 --> 285
    line [97, 100, 104, 120, 145, 165, 177, 188, 197, 206, 216, 224, 226, 237, 243, 249, 258, 260, 262, 263, 265, 266, 268, 268]
```

2026-11-14 97 → 2026-12-13 268（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c1e17a68abcd` · [字段定义](../../DATASET.md)*
