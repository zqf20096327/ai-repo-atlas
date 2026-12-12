# Fzkuji/OpenProgram

⭐ 449 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 个人维护 · 中文 README

**开源 agent harness：用 Python 程序编写与运行 LLM agent**

OpenProgram 是一个开源 agent harness，agent 以 Python 程序形式编写：分支、重试与校验是普通代码，模型调用通过 self(...) 完成；agent 可向自身类写入新方法作为下一轮可调用的工具。每次模型/函数调用是可检查、分支与重放的图节点。提供桌面 App、Web UI、终端 UI 与 CLI 四种界面，支持计划任务常驻运行、后台操作计算机，并通过 Telegram/Discord/Slack/微信接收消息。声明支持 300+ 模型提供商与本地模型。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 即 Python 程序：分支、重试与校验为普通代码，self(...) 为模型调用
- agent 可向自身类写入新方法，下一轮成为可调用工具
- 每次模型/函数调用是可检查、分支、重放的图节点
- 桌面 App、Web UI、终端 UI、CLI 四种界面与常驻调度任务

## 适用场景

- 用 Python 编写带校验与重试的工作流和 agent
- 在桌面工作区中并排管理聊天、文件、终端与内置浏览器
- 运行常驻计划任务并通过即时通讯软件交互

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L47:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 22 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 258 --> 459
    line [274, 291, 314, 328, 342, 352, 354, 362, 366, 374, 384, 394, 403, 405, 411, 415, 410, 411, 413, 419, 435, 443]
```

2026-11-15 274 → 2026-12-12 443（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d0f0107fbeac` · [字段定义](../../DATASET.md)*
