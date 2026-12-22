# esahin99/personal-ai-agent

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/esahin99/personal-ai-agent) · [官网](https://esahin99-personal-ai-agent-appstreamlit-app-juhhyg.streamlit.app/) · 个人维护

**个人 AI 助手：通过多步工具调用管理日历、任务与笔记**

Python 编写的个人助手，通过手写的 agent 循环（未用框架）执行多步任务：覆盖待办、日历、笔记、工作区文件的 21 个工具，外加服务端 web search/fetch。数据存于本地 SQLite 与文件夹；删除/覆盖类操作先暂停等待用户批准；Telegram 后台进程发送提醒；带 21 个多步任务的状态型评测集。提供终端 CLI 与 Streamlit Web 界面，模型使用 Claude API（含 prompt caching 与拒绝时回退模型重试）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个工具覆盖待办/日历/笔记/文件，本地 SQLite 存储
- 删除或覆盖类操作暂停等待用户 Approve/Decline
- 基于最终状态而非工具调用匹配的 21 任务评测
- Telegram 提醒由无需 API 调用的后台进程发送

## 适用场景

- 用自然语言安排日程、待办与提醒
- 在执行删除/覆盖前需要人工批准的个人助手
- 复现多步 agent 的评测流程（固定时间与初始状态）

## 场景标签

`AI 助手` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L8: A personal assistant that plans and carries out **multi-step tasks** with tools: your
> L40: - **21 tools** over a local SQLite database and a workspace folder, plus web search and
> L242: Python · Claude API (Opus 5.5, tool use, server-side web search) · SQLite ·

## 星数曲线

```mermaid
xychart-beta
    title "esahin99/personal-ai-agent 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `033e3cdcbd20` · [字段定义](../../DATASET.md)*
