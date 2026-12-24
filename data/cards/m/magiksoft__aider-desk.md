# magiksoft/aider-desk

⭐ 1,503 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/magiksoft/aider-desk) · [官网](https://aiderdesk.dev) · 组织维护

**面向专业工程师的 AI 编码编排桌面平台**

开源自桌面（Electron）应用，起源于 Aider CLI 的图形界面，现定位为 AI 辅助开发的编排层：以项目/任务组织多个代码库，用 Git worktrees 隔离各任务，提供变更 diff 审阅与工具执行审批门，通过向量嵌入（LanceDB）与仓库映射管理上下文，支持子代理、多模型切换、扩展系统、MCP 双向接入、REST API 与 IDE 连接插件。数据本地存储。从 Releases 下载安装包，另有 npm/Docker/Homebrew/Scoop 等途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Git worktrees 任务隔离与内置合并工作流
- diff 审阅与 shell/文件操作的工具审批门
- LanceDB 向量嵌入驱动的智能上下文与语义搜索
- 扩展系统：生命周期钩子、自定义工具、注入 React 组件

## 适用场景

- 在统一界面里管理多个仓库的 AI 辅助开发任务
- 要求 AI 每次改动先经人工审阅再落盘
- 通过 worktree 并行进行多任务实验而不影响主分支
- 接入 Jira/Linear 等企业数据源作为 AI 上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: AiderDesk is an open-source agentic platform that puts **you** back in the driver's seat of AI-assisted development
> L25: Originally created as a graphical user interface for the powerful Aider CLI, it has evolved into a comprehensive or
> L47: - 🤖 **Subagents & Multi-Model Orchestration:** Delegate complex, multi-step problems to specialized subagents. Defi

## 星数曲线

```mermaid
xychart-beta
    title "magiksoft/aider-desk 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1472 --> 1505
    line [1474, 1475, 1477, 1481, 1483, 1485, 1486, 1487, 1488, 1491, 1493, 1494, 1496, 1498, 1499, 1500, 1502, 1501, 1502, 1503]
```

2026-11-25 1,474 → 2026-12-24 1,503（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f18792339b96` · [字段定义](../../DATASET.md)*
