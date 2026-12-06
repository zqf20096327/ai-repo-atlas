# codecast-sh/codecast

⭐ 53 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/codecast-sh/codecast) · [官网](https://codecast.sh) · 组织维护

**团队与编码 agent 共用的协作工作区：会话、任务、决策统一管理**

Codecast 以后台守护进程监视本机或云主机上已有编码 agent 写入的历史文件，将 Claude Code、Codex、Cursor、Gemini、OpenCode 等的会话实时同步进一个工作区。功能包括按待办对象排序的收件箱、跨会话检索与行级溯源（cast blame）、人机共用的聊天频道与语音转录、以 agent 为负责人的任务看板、人工决策队列、带审批门的自动化工作流、发布页面，以及 Linear/GitHub 双向同步。安装为预编译二进制，支持 macOS/Linux/Windows 与自托管。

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

- 守护进程监视 agent 历史文件，无需改配置即可同步会话
- cast search/ask/blame 支持跨会话检索、问答与逐行会话溯源
- 决策队列集中收集需人工裁决的选项并回传给会话
- 自动化触发器、工作流与人工审批门

## 适用场景

- 一人并行运行数十个编码 agent 并统一分派与审阅
- 把代码每一行追溯到写出它的 agent 会话
- 团队频道中让 agent 汇报进展并响应 @ 提及
- 夜间定时/事件触发 agent 工作流并人工把关

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: Codecast is the workspace where a team works alongside its coding agents. Chat, calls, tasks, docs, pull requests a
> L19: It works with the agents you already run. A background daemon watches the history files they write, on your laptop 

## 星数曲线

```mermaid
xychart-beta
    title "codecast-sh/codecast 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06"]
    y-axis "stars" 40 --> 54
    line [41, 43, 46, 47, 48, 50, 51, 52, 53, 53]
```

2026-11-06 41 → 2026-12-06 53（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `0c298ea5fb49` · [字段定义](../../DATASET.md)*
