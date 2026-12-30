# YujxZJCN/HiDesign

⭐ 110 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/YujxZJCN/HiDesign) · 个人维护 · 中文 README

**产品团队的开源原型工作区：从想法到可交互 HTML**

面向 PM、设计师与工程师的协作原型工作区，分三个阶段推进：从提示词或截图生成产品简报与方向卡片，在嵌入式 Excalidraw 画布上多人实时绘制流程线框，再在沙箱预览中生成并直接编辑 HTML 原型。支持画布点击改样式并回写源码、可视化标注驱动的 AI 修订、版本树与视觉 diff、4 级 RBAC 工作区。模型侧自带 35 套设计系统、样式 linter，通过自带 API key 或本地 codex/claude CLI 调用，本地单用户模式可无 key 体验完整示例项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Idea→Sketch→Prototype 三阶段流程，嵌入 Excalidraw 多人实时协作（CvRDT 同步）
- Direct Edit：点击渲染元素改文本/排版/颜色并回写 HTML 源码，支持撤销重做
- 35 套内置品牌设计系统，支持 URL 提取、Figma Tokens/Tailwind 导入与远程订阅同步
- 自带 key 接入多家云模型，或经本地 MCP 桥使用已登录的 codex/claude CLI

## 适用场景

- 产品团队对齐需求范围并共同绘制多屏流程线框
- 生成可交互 HTML 原型并邀请利益相关者评论评审
- 导出 React + Vite + Tailwind 项目交给开发接手
- 自托管团队原型平台并对接自有模型与设计系统

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Open-source prototyping workspace for product teams — from rough ideas to live HTML.
> L23: HiDesign brings PMs, designers, and engineers into one shared project: align on scope, sketch multi-screen flows, a
> L111: Use your own keys for **OpenRouter**, **Anthropic**, **OpenAI**, **Google AI Studio (Gemini)**, or **DeepSeek** (e

## 星数曲线

```mermaid
xychart-beta
    title "YujxZJCN/HiDesign 星数(近 14 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-30"]
    y-axis "stars" 19 --> 118
    line [27, 33, 34, 35, 36, 37, 65, 99, 101, 102, 103, 106, 108, 110]
```

2026-12-07 27 → 2026-12-30 110（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `97e9e7668e94` · [字段定义](../../DATASET.md)*
