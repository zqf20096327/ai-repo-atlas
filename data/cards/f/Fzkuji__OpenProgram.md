# Fzkuji/OpenProgram

⭐ 405 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://fzkuji.github.io/OpenProgram/) · 个人维护

**给开发者的开源 agent 框架：用 Python 程序编写可自主编程的 agent**

开源的 agent harness，将 agent 实现为普通 Python 程序：分支、重试与校验是常规代码，模型调用通过 self(...) 完成；agent 可向自身类写入新方法，下一轮成为可调用工具。每次模型/函数调用是可检查、分支与回放的图节点，子 agent 在独立分支运行。提供桌面应用、Web UI、终端 UI 与 CLI 四种形态，支持定时任务、后台计算机操作，以及通过 Telegram/Discord/Slack/WeChat 对话。采用 AGPL-3.0 许可。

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

- agent 即 Python 程序，self(...) 为模型调用
- agent 可向自身类写入新方法并转为可调用工具
- 每次调用以图节点记录，可检查、分支与回放
- 桌面/Web/终端/CLI 四种运行形态，支持定时常驻任务

## 适用场景

- 用 Python 代码编排带分支重试的 LLM agent
- 构建能读写文件、操作浏览器与终端的工作区 agent
- 部署定时运行、跨设备接入的常驻自动化任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L47:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.
> L54:  Any model 300+ providers and local models; several keys per provider, switched automatically at a limit.

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 261 --> 418
    line [274, 291, 314, 328, 342, 352, 354, 362, 366, 374, 384, 394, 403, 405, 405]
```

2026-11-15 274 → 2026-12-01 405（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6b39a72091a7` · [字段定义](../../DATASET.md)*
