# bruce601080102/MemoWagon

⭐ 12 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bruce601080102/MemoWagon) · 个人维护 · 中文 README

**给 Claude Code 与 Codex 用户的本地项目记忆工作台**

本地运行的项目记忆工作台：为 Claude Code 和 Codex 等编码 agent 保存项目决策与对话来源，新会话检索相关记录并展示来源 ID，可通过 MCP 以 stdio/HTTP 方式接入其他客户端。提供三种工作模式——项目聊天、单任务（开发/审查/测试分角色）、分阶段目标。数据存储在本地，云端按任务提供上下文并计入账户用量。依赖 Python 3.11+ 与 Git，经 pip 安装后运行本地 Web 控制台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话项目记忆检索，新会话可追溯决策来源 ID
- 本地 MCP 服务器暴露 get_context、get_work_overview 等工具
- 单任务模式为开发、审查、测试分配角色
- 提供 Skills 打包备份与跨工具共享

## 适用场景

- 在 Claude Code 与 Codex 之间切换而不重复交代项目规则
- 回溯某条规则是在哪次对话中被修改的
- 让审查与测试角色独立于开发角色执行任务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A local workspace for Claude Code and Codex.
> L102: **Keep your terminal or app.** The demo uses MemoWagon’s **Project chat**, which looks up relevant records when yo
> L108: MCP also exposes `get_work_overview` for progress. The client has to call the tools. MemoWagon can retrieve its ow

## 星数曲线

```mermaid
xychart-beta
    title "bruce601080102/MemoWagon 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-31 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `017d0ce15920` · [字段定义](../../DATASET.md)*
