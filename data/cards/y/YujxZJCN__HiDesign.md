# YujxZJCN/HiDesign

⭐ 112 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/YujxZJCN/HiDesign) · 个人维护 · 中文 README

**给产品团队的 AI 原型工作区：从想法到可交互 HTML 原型**

面向 PM、设计师与工程师的共享原型工作区，分三阶段工作流：将简短提示或截图转为可编辑 Product Brief 与方向卡片；在嵌入 Excalidraw 画布上多人实时绘制多屏流程；在沙箱预览中生成并直接编辑 HTML 原型（DOM 级编辑、状态切换、视觉批注）。模型侧由用户自带 API key 或复用本机已登录的 codex/claude CLI，经内置本地 MCP 桥调用。支持设计系统抽取/导入/订阅、实时协作（WebSocket+SSE）、版本树与视觉 diff、4 级 RBAC。本地单用户模式无需数据库，团队自托管需 PostgreSQL 16 与 MinIO。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段流程：Product Brief → Excalidraw 线框 → 可交互 HTML 原型
- 画布直接编辑 DOM，导出 React/Vite 项目、离线 HTML、tsx 或 PDF
- 35 个内置品牌设计系统，支持 URL 抽取、token 导入与远程订阅
- 用户自带 key（OpenRouter/Anthropic/OpenAI/Gemini/DeepSeek）或本机 codex/claude CLI（本地 MCP 桥）

## 适用场景

- 产品团队在共享项目中从想法对齐到多屏原型
- 用自有设计系统和模型生成并直接改 HTML 原型
- 多人协作评审：评论、@提及、版本树与视觉 diff
- 自托管给团队用，含 RBAC 与分享链接

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L23: HiDesign brings PMs, designers, and engineers into one shared project: align on scope, sketch multi-screen flows, a
> L51: Turn a short prompt or pasted reference screenshot into an editable **Product Brief**, three **Product Direction** 
> L67: Generate interactive single-page or multi-screen HTML prototypes inside a sandboxed preview:
> L111: Use your own keys for **OpenRouter**, **Anthropic**, **OpenAI**, **Google AI Studio (Gemini)**, or **DeepSeek** (e

## 星数曲线

```mermaid
xychart-beta
    title "YujxZJCN/HiDesign 星数(近 17 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 120
    line [27, 33, 34, 35, 36, 37, 65, 99, 101, 102, 103, 106, 108, 110, 111, 112, 112]
```

2026-12-07 27 → 2027-01-02 112（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d2778d0c4120` · [字段定义](../../DATASET.md)*
