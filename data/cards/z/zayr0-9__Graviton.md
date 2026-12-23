# zayr0-9/Graviton

⭐ 30 · TypeScript · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/zayr0-9/Graviton) · [官网](https://yggchat.com/) · 个人维护

**本地优先的 AI 工作区与 agent harness：分支对话+工具调用**

本地运行的 AI 工作区，围绕分支对话与树状导航组织 LLM 工作流，支持文件读写、代码搜索、shell 命令与工具调用。数据存于本地 SQLite，无账号与云同步；工具可在聊天内沙箱 iframe 渲染为"AI Apps"；提供持久后台 agent（Beta）、自定义工具、MCP 集成与技能包，并配 VS Code 扩展。基于 Node.js 22/Electron 从源码构建，AGPL-3.0 许可，官方声明成熟后再评估改为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次编辑即分支的树状对话工作流（Heimdall tree）
- 工具返回 HTML 在聊天内沙箱渲染为 AI Apps
- 内置工具+自定义工具+MCP 集成+技能包
- 桌面模式下的持久后台 agent 循环（带权限门控）

## 适用场景

- 以分支方式探索问题的多个方向而不污染上下文
- 在聊天中通过工具生成仪表盘/编辑器等交互界面
- 用 VS Code 扩展把工作区文件作为对话上下文

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Graviton is a **local-first AI workspace** and an **agent harness**:
> L6: it can **read & write files**, **search code**, **run shell commands**, and **invoke tools**—while also supporting *
> L62: - **MCP integration**

## 星数曲线

```mermaid
xychart-beta
    title "zayr0-9/Graviton 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-24 30 → 2026-12-23 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8028cefba338` · [字段定义](../../DATASET.md)*
