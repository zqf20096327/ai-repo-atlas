# codecast-sh/codecast

⭐ 56 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/codecast-sh/codecast) · [官网](https://codecast.sh) · 组织维护

**团队与编码 Agent 同处一处的协作工作区**

Codecast 是一个将团队工作与编码 Agent 会话合并的协作工作区：聊天、通话、任务、文档、PR 与决策集中管理，Agent 会话作为成员加入。后台守护进程监视本地 Agent 历史文件并实时同步会话；收件箱按“谁需行动”排序，决策队列集中需人工抉择的事项；所有会话形成可搜索的永久记录，支持 cast blame 将代码行追溯到产生它的会话。安装为预编译二进制，无需运行时，支持 macOS/Linux/Windows。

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

- 守护进程监视本地 Agent 历史文件，实时同步会话到工作区
- cast blame/cast ask 将代码行与会话关联，支持跨会话语义搜索
- 任务、PR、自动化工作流均绑定具体会话，含审批门与定时触发
- 支持从一个任务启动 Agent、会话中途切换 Agent/模型、云端主机运行

## 适用场景

- 同时管理几十个编码 Agent 并跟踪各自的会话状态
- 把需要人工决策的事项集中到队列一次性处理
- 通过 cast ask/blame 检索团队历史会话并追溯代码来源

## 场景标签

`编码 Agent` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L17: Codecast is the workspace where a team works alongside its coding agents. Chat, calls, tasks, docs, pull requests a
> L19: It works with the agents you already run. A background daemon watches the history files they write, on your laptop 

## 星数曲线

```mermaid
xychart-beta
    title "codecast-sh/codecast 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 49 --> 57
    line [50, 51, 52, 53, 54, 55, 56, 56]
```

2026-11-22 50 → 2026-12-21 56（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `78b02fcc57da` · [字段定义](../../DATASET.md)*
