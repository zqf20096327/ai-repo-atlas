# maplexrain/unyra

⭐ 201 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/maplexrain/unyra) · 个人维护 · 中文 README

**本地优先的 AI 探索式学习桌面应用：把问题变成可积累的知识节点**

基于 Electron + React + TypeScript 的桌面学习应用。用户输入想理解的问题，由三个长期角色 Agent（导师龟、测验龟、设计龟）组成群聊，生成大纲树与知识节点，撰写含公式、图表、交互组件的教学文档，并出题、批改、讲解错题。数据（用户、目标、文档、会话、附件）存于本机；Agent 通过 Worker 沙箱中的 `execute` 工具调用文档、节点、考试、网络等 API。支持 Markdown/HTML/DOCX/EPUB/PDF/网页/视频等材料阅读，插件与 MCP、SKILL.md 技能可扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 目标→大纲→节点→文档的学习路径，节点依赖构成图
- 三个长期角色 Agent 群聊分工：授课、出题批改、交互课件
- 本地优先：数据存本机，模型请求仅发往用户配置的 provider
- 每个 Agent 独立配置模型、提示词、MCP 服务器与技能

## 适用场景

- 把一个想搞懂的问题展开成长期系统学习的大纲与课程
- 读代码库、排查报错等一次性任务的 AI 辅助阅读
- 在本地完整管理文档、视频、PDF 与网页学习材料并做题复习

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  **A local-first AI desktop app for exploratory learning**
> L29: - **AI writes directly**. Agents use the single `execute` tool to call document, node, exam, web, and other APIs in
> L31: - **Local-first**. Users, goals, documents, conversations, and attachments live on your machine; model requests go 

## 星数曲线

```mermaid
xychart-beta
    title "maplexrain/unyra 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 152 --> 205
    line [156, 157, 158, 162, 163, 164, 167, 174, 177, 181, 184, 192, 198, 201, 201]
```

2026-12-04 156 → 2027-01-02 201（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3c0bfb568373` · [字段定义](../../DATASET.md)*
