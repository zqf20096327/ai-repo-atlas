# YujxZJCN/HiDesign

⭐ 108 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/YujxZJCN/HiDesign) · 个人维护 · 中文 README

**给产品团队的原型工作台：从想法到可交互 HTML**

面向 PM、设计师与工程师的协作式原型工作区，流程分三阶段：从提示词或截图生成产品简报与方向卡片、在嵌入式 Excalidraw 画布上多人实时绘制流程图、在沙盒预览中生成并直接编辑 HTML 原型。模型侧支持自带云 API key（AES-256-GCM 加密存储）或复用本机已登录的 codex/claude CLI 经本地 MCP 桥调用。内置 35 套设计系统、WebSocket 实时协作、版本树与可视化 diff、RBAC 权限；单机 Node.js 即可运行，团队自托管需 PostgreSQL 16 与 MinIO。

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

- 三阶段流程：产品简报/方向卡 → Excalidraw 多人画布 → 可交互 HTML 原型
- Direct Edit：点击渲染元素直接改样式并回写 HTML 源码，支持撤销重做
- 自带 35 套设计系统，支持从 URL 提取、导入 W3C/Figma tokens、订阅远程源
- 版本树、里程碑、分支与可视化/CSS token diff，4 级 RBAC 多工作区

## 适用场景

- 团队在同一项目里对齐需求、画流程、迭代原型
- 用自己的 API key 或本地 codex/claude CLI 生成原型页面
- 从现有站点或 tokens 文件提取品牌设计系统保持风格一致
- 自托管给团队做原型评审与版本管理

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
    title "YujxZJCN/HiDesign 星数(近 14 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 19 --> 116
    line [27, 33, 34, 35, 36, 37, 65, 99, 101, 102, 103, 106, 108, 108]
```

2026-12-07 27 → 2026-12-26 108（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fc2b01263a23` · [字段定义](../../DATASET.md)*
