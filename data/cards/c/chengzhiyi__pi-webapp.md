# chengzhiyi/pi-webapp

⭐ 15 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/chengzhiyi/pi-webapp) · [官网](https://pi.emath.top/) · 个人维护 · 中文 README

**为 Pi 编码 agent 提供对话、文件、终端与 Git 一体的工作台**

pi-webapp 是围绕 Pi 编码 agent 的工作台界面：在同一工作区内并排提供 agent 会话、工作区文件浏览、交互式终端和 Git 审查（diff 查看、暂存、提交、分支与历史）。支持多项目独立会话、流式回复、推理与工具调用展示、token 用量与执行轨迹，可切换模型与思考级别。提供两条入口：浏览器内运行 npx 命令（需 Node.js 22.19+）或 Electron 桌面应用（内置 Node 与 Pi）。可选官方插件 Excalidraw 与 OpenPencil。界面复用 Pi 的会话存储、技能与扩展生态，本身不替换 agent 引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同一工作区并排展示 agent 会话、文件、终端与 Git 审查
- 多项目会话独立运行，切换界面不中断后台任务
- 可选插件将对话转为可编辑的 Excalidraw 图表和 OpenPencil 设计稿
- 浏览器与桌面（Electron，内置 Node/Pi）两种入口

## 适用场景

- 在一个界面里跟踪编码 agent 的改动、跑命令并审查 diff
- 同时推进多个项目的 agent 任务而不互相打断
- 让 Pi 在对话中直接生成架构图或 UI 设计稿

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: - **Build on Pi, not around it.** Keep Pi's session storage, model choices, skills, and extension ecosystem. The in
> L78: |**Models, skills, and plugins**|Configure providers and models, manage Pi packages/extensions/skills, and toggle b

## 星数曲线

```mermaid
xychart-beta
    title "chengzhiyi/pi-webapp 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 4 --> 16
    line [5, 10, 12, 13, 14, 13, 14, 15, 15]
```

2026-11-08 5 → 2026-12-29 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `995eafe5b65e` · [字段定义](../../DATASET.md)*
