# Fzkuji/OpenProgram

⭐ 568 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 个人维护 · 中文 README

**Agent 即 Python 程序的开源 agent 运行框架与工作台**

开源 agent harness，将 agent 表示为 Python 程序：分支、重试与校验是普通代码，self(...) 是一次模型调用；agent 可向自身类写入新方法作为下一轮可调用的工具，每次模型/函数调用记录为可检查、分支与重放的图节点。提供桌面 App（macOS/Windows/Linux 安装包）、CLI、Web 与终端 UI 四种形态，内置浏览器与后台 computer use，支持计划任务与 Telegram/Discord/Slack/WeChat 接入。AGPL-3.0 许可，附论文引用。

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

- agent 即 Python 程序：分支、重试、校验以代码表达，模型决策由代码保证执行
- agent 可自我编程：写入自身类的新方法在下一轮成为可调用工具
- 图结构执行记录：每个节点可检查、分支与重放，子 agent 在独立分支工作
- 桌面 App、CLI、Web、TUI 多形态，支持计划任务与聊天平台常驻接入

## 适用场景

- 用 Python 编写带分支与校验的 agent 工作流
- 在本地工作台中让 agent 操作浏览器与桌面应用
- 为自研系统构建基于 SDK 的 agent 应用

## 场景标签

`Agent 框架` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L57:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.
> L64:  Any model 300+ providers and local models; several keys per provider, switched automatically at a limit.

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 354 --> 501
    line [366, 374, 384, 394, 403, 405, 411, 415, 410, 411, 413, 419, 435, 443, 449, 454, 461, 465, 474, 482, 484, 487, 481, 482, 489]
```

2026-11-25 366 → 2026-12-24 489（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `65b772211f44` · [字段定义](../../DATASET.md)*
