# Fzkuji/OpenProgram

⭐ 634 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 个人维护 · 中文 README

**面向开发者的开源 Agent 运行框架：Agent 即 Python 程序**

开源 agent harness，将 agent 表达为 Python 程序：分支、重试、校验是普通代码，self(...) 是模型调用；agent 可向自身类写入新方法并在下一轮作为工具调用。执行过程以图（节点）形式可检查、分支与重放，子 agent 在独立分支上运行。提供桌面 App（聊天/文件/终端/内置浏览器/computer use）、Web UI、TUI 与 CLI 四种形态，支持定时任务、跨重启目标与 Telegram/Discord/Slack/WeChat 接入。AGPL-3.0 许可，附论文引用。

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

- Agent 即 Python 程序：分支/重试/校验为普通代码，self(...) 为模型调用
- agent 可将新方法写入自身类，下一轮成为可调用工具
- 每次运行以图为节点结构，可检查、分支与重放
- 桌面 App/CLI/Web/TUI 多形态，支持 300+ 模型提供方与本地模型

## 适用场景

- 用 Python 代码编写带分支与校验的 agent 工作流
- 在桌面工作区中让 agent 操作文件、终端与浏览器
- 通过 Telegram/Discord/Slack/WeChat 与常驻 agent 对话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L57:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 359 --> 659
    line [384, 394, 403, 405, 411, 415, 410, 411, 413, 419, 435, 443, 449, 454, 461, 465, 474, 482, 484, 487, 481, 482, 489, 568, 634]
```

2026-11-27 384 → 2026-12-26 634（+250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f95955989f1e` · [字段定义](../../DATASET.md)*
