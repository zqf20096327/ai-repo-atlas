# YujxZJCN/HiDesign

⭐ 99 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/YujxZJCN/HiDesign) · 个人维护 · 中文 README

**给产品团队的原型工作台：从想法对齐到可交互 HTML 原型**

将产品经理、设计师与工程师纳入同一项目的自托管原型工作台，流程分三个阶段：从提示词或截图生成产品简报与方向卡片、在嵌入式 Excalidraw 画布上多人实时绘制流程草图、在沙箱预览中生成并直接编辑 HTML 原型。模型通过自带 API key（AES-256-GCM 加密存储）或本机已登录的 codex/claude CLI 经本地 MCP 桥接入；支持 4 级 RBAC、版本树与可视化 diff，本地 Node.js 单用户模式无需数据库。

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

- 三阶段工作流：产品简报生成→Excalidraw 协作画布→沙箱内可编辑 HTML 原型
- 画布点击直接修改元素并回写 HTML 源码，导出 React 18 + Vite + Tailwind 项目/离线 HTML/.tsx/PDF
- 自带 key 接入 OpenRouter/Anthropic/OpenAI/Gemini/DeepSeek，或经本地 MCP 桥使用 codex/claude CLI
- WebSocket 实时协作（CvRDT 与 3-way merge）、版本树、4 级 RBAC 与中英文界面切换

## 适用场景

- 产品团队在写代码前对齐需求范围并确定产品方向
- 多人同时在画布上绘制多屏流程草图并实时评审
- 生成可交互原型后点击元素直接改样式并导出 React 代码交接
- 自托管部署供团队使用自有模型与设计系统生成原型

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L18: HiDesign brings PMs, designers, and engineers into one shared project: align on scope, sketch multi-screen flows, a
> L53: Generate interactive single-page or multi-screen HTML prototypes inside a sandboxed preview:
> L97: Use your own keys for **OpenRouter**, **Anthropic**, **OpenAI**, **Google AI Studio (Gemini)**, or **DeepSeek** (en

## 星数曲线

```mermaid
xychart-beta
    title "YujxZJCN/HiDesign 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 20 --> 106
    line [27, 33, 34, 35, 36, 37, 65, 99]
```

2026-12-07 27 → 2026-12-18 99（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `20cc7f712600` · [字段定义](../../DATASET.md)*
