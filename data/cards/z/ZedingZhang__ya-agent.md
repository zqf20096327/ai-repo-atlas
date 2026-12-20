# ZedingZhang/ya-agent

⭐ 24 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ZedingZhang/ya-agent) · 个人维护 · 中文 README

**面向 DeepSeek 的桌面与 CLI agent，以持久命名 bot 管理任务**

Ya 是围绕 DeepSeek 模型构建的桌面（Electron）与 CLI 双形态 agent：用户为重复性工作创建持久命名 bot，每个 bot 携带常设指令、会话历史、草稿与单文件夹访问授权，历史存于本地。长期记忆经 octop-memory 以 SQLite 存储并需人工审核后召回；文件工具写入前展示 diff 且不可删除文件；CLI 的 shell 执行需单独确认且不沙箱。支持 ToA 多 agent 协调（最多两个 worker）、SKILL.md 技能、MCP 工具与双语界面。默认模型为 DeepSeek-V4.1-Flash-1017。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久命名 bot：常设指令、历史、草稿与文件夹授权跨重启保留
- 本地 SQLite 记忆（octop-memory），仅人工批准的记忆卡被召回
- 文件工具写入前 diff 审批；CLI shell 执行需独立确认
- ToA 协调最多两个 worker，SKILL.md 技能与 MCP 工具接入

## 适用场景

- 为重复性开发任务维护专属 bot 并保留上下文
- 让 agent 修改本地代码并逐条审批文件 diff 与命令
- 通过 SKILL.md 复用既有工作流或接入 MCP 工具

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Ya is a desktop and CLI agent for DeepSeek built around **persistent named bots instead of disposable sessions**.
> L7: Rather than opening throwaway chat sessions, you keep dedicated bots for recurring jobs—each with its own name, opti

## 星数曲线

```mermaid
xychart-beta
    title "ZedingZhang/ya-agent 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-20"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-21 23 → 2026-12-20 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c452c9745f3a` · [字段定义](../../DATASET.md)*
