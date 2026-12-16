# Fzkuji/OpenProgram

⭐ 465 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 个人维护 · 中文 README

**Agent 即 Python 程序的开源 harness：可编程任务、应用与 agent 本身**

开源 agent harness，将 agent 表示为 Python 程序：分支、重试与校验是普通代码，self(...) 为模型调用；agent 可向自身类写入新方法，下一轮作为可调用工具。提供桌面 App（内置聊天、文件、终端、浏览器与 computer use）与 CLI/Web/TUI 多形态，支持 300+ 模型提供商与本地模型、定时任务、跨设备聊天接入。以 AGPL-3.0 许可发布，附论文引用与更新日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 即 Python 程序，模型调用经代码校验的固定决策菜单
- agent 自编程：新方法写入自身类并成为可调用工具
- 图结构会话：每个节点可检查、分支与重放
- 300+ 提供商与本地模型，多 key 自动切换

## 适用场景

- 用 Python 代码编排带分支与校验的 agent 工作流
- 通过桌面工作区或 CLI 接入多提供商模型进行对话与任务执行
- 运行常驻定时任务并从 Telegram/Discord/Slack/WeChat 聊天
- 让 agent 在后台操作桌面应用与浏览器页面

## 场景标签

`Agent 框架` `AI 助手` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L59:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.
> L66:  Any model 300+ providers and local models; several keys per provider, switched automatically at a limit.

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 274 --> 482
    line [291, 314, 328, 342, 352, 354, 362, 366, 374, 384, 394, 403, 405, 411, 415, 410, 411, 413, 419, 435, 443, 449, 454, 461, 465]
```

2026-11-17 291 → 2026-12-16 465（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `15906b5eff58` · [字段定义](../../DATASET.md)*
