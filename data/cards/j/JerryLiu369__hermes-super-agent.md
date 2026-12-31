# JerryLiu369/hermes-super-agent

⭐ 14 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/JerryLiu369/hermes-super-agent) · [官网](https://hermes-agent.nousresearch.com/marketplace/super-agent) · 个人维护 · 中文 README

**Hermes Agent 插件：把聊天助手变成带后台子代理的秘书团队**

作为 Hermes Agent 的插件运行，将单个聊天助手组织为主代理加后台子代理的协作结构：主代理保持在对话中即时响应，慢任务通过 delegate_task 委派给子代理，任务结果经校验后送达用户并记录到本地 SQLite 任务账本（ledger.db）。插件以纯 Python hooks 与 tool_execution 中间件运行在 Hermes 进程内，无额外 LLM 调用、无外部守护进程；机制包括 60/120 秒回合时间预算、子代理结构化简报注入、重复调用 3 次警告/5 次停止、needs_decision 上报，以及平台白名单（默认仅 weixin）。从 0.2.0 起由 hermes-proactive-agent 改名而来。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主代理回合时间预算（60 秒提醒/120 秒暂停编辑与命令），保持聊天响应
- 子代理任务附带结构化简报：最近 6 条消息、USER.md/MEMORY.md、运行中子代理与未完成任务记录
- 跨全程追踪工具调用：同一调用第 3 次警告、第 5 次停止并要求 blocked 上报
- 本地 SQLite 任务账本（ledger.db）持久化任务历史

## 适用场景

- 在微信等消息应用中使用 Hermes 聊天助手且不希望长任务阻塞回复
- 委派构建/调试等慢任务给子代理并要求校验过的结果
- 多个子代理并行修改文件时避免互相覆盖

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Hermes Super Agent (`super-agent`)** is a plugin for Hermes Agent that turns one chat assistant into a small team
> L15: Built for talking to Hermes from a messaging app, the plugin runs as pure Python hooks and `tool_execution` middlew

## 星数曲线

```mermaid
xychart-beta
    title "JerryLiu369/hermes-super-agent 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-31"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-01 12 → 2026-12-31 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6361df7adbf7` · [字段定义](../../DATASET.md)*
