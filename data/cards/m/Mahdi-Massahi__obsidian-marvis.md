# Mahdi-Massahi/obsidian-marvis

⭐ 15 · TypeScript · MIT · 推送 2026-10-31 · [GitHub](https://github.com/Mahdi-Massahi/obsidian-marvis) · 个人维护

**Obsidian 项目规划与习惯追踪插件，带 Gemini 语音 AI 助手**

面向 Obsidian 的多视图项目规划与习惯追踪插件：项目、里程碑、任务、日志、习惯与事件均以带 frontmatter 的 markdown 笔记为数据源，Kanban、Gantt 时间线、日历、表格四种视图渲染同一份数据。AI 部分包括基于 Google Gemini Live 的语音/文本助手（感知当前项目与打开的笔记，写入需确认弹窗，自带 API key）以及将项目文件夹接入 Claude Code、Cursor 等编码代理的 marvis-project skill，支持多代理会话并行操作不同任务。开发经 npm 构建，通过 symlink 安装到插件目录测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种视图（Kanban/Gantt 时间线/日历/表格）渲染同一份 markdown 笔记数据
- Gemini Live 语音/文本助手，感知当前项目与焦点笔记，写入经确认弹窗
- 每个项目生成 marvis-project skill 供 Claude Code/Cursor 等代理读取并更新任务
- 支持 Obsidian iOS/Android 移动端及 macOS Apple Calendar 单向同步

## 适用场景

- 在 Obsidian 中用看板和甘特图管理个人或团队项目
- 通过语音对话快速添加任务和查询今日安排
- 让 Claude Code/Cursor 等 AI 编码代理直接认领和更新项目任务

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: A multi-view project planner and habit tracker for Obsidian. Projects, milestones, tasks, logs, habits and events ar
> L19: Talk to your planner — voice or text — via **Google Gemini Live**. Knows your projects and the note you have open, 
> L25: Symlink a Marvis project folder into your code repo and the bundled **`marvis-project` skill** teaches Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "Mahdi-Massahi/obsidian-marvis 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `02f2a53a8040` · [字段定义](../../DATASET.md)*
