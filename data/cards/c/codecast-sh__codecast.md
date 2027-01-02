# codecast-sh/codecast

⭐ 59 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/codecast-sh/codecast) · [官网](https://codecast.sh) · 组织维护

**团队与编码 agent 共用的协作工作区：会话、任务、PR 一处管理**

Codecast 是一个让团队与编码 agent 同处一个工作区的协作平台：聊天、通话、任务、文档、PR 与决策集中管理，Claude Code、Codex、Cursor、Gemini 等 agent 作为团队成员参与。核心机制是后台守护进程监视本地 agent 历史文件并实时同步会话，无需重新配置现有 agent；收件箱按谁需行动排序会话，决策队列收集需人工裁决的选择，cast search/ask/blame 提供跨会话检索与代码行级溯源。以预编译二进制安装，支持 macOS/Linux/Windows，另有自托管选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 后台守护进程监视 agent 历史文件，实时同步会话，无需重新配置
- cast blame 将代码每行归因到写出它的会话，git trailer 联动 git log
- 决策队列收集仅人工可做的选择，答案回传给发起会话
- 自动化支持触发器、工作流与人工审批门

## 适用场景

- 一人管理多个编码 agent，收件箱分诊等待输入的会话
- 团队检索历史 agent 会话，向全部对话提问
- 任务分配给 agent，从任务直接启动绑定会话
- PR 所属会话在收到评审或检查失败时自动唤醒修复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Codecast is the workspace where a team works alongside its coding agents. Chat, calls, tasks, docs, pull requests a
> L19: It works with the agents you already run. A background daemon watches the history files they write, on your laptop 
> L21: One person can run dozens of agents and still be in command of them. An inbox sorts every session by who acts next.

## 星数曲线

```mermaid
xychart-beta
    title "codecast-sh/codecast 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 52 --> 60
    line [53, 54, 55, 56, 57, 59, 59]
```

2026-12-04 53 → 2027-01-02 59（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `7657aed10aa9` · [字段定义](../../DATASET.md)*
