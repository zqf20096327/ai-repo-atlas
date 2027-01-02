# Fzkuji/OpenProgram

⭐ 665 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 组织维护 · 中文 README

**开源 agent 框架：agent 即 Python 程序，可编排模型调用**

OpenProgram 是一个开源 agent harness，核心机制是把 agent 写成普通 Python 程序：分支、重试与校验是常规代码，模型调用通过 self(...) 完成，每轮调用以图节点形式可检查、分支与重放；agent 能向自身类写入新方法作为下一轮可调用的工具。分发形态包括桌面 App（macOS/Windows/Linux 安装包）、Web 工作区、TUI 与 CLI；支持接入外部 agent（Claude Code、Codex 等）、定时任务常驻与 300+ 模型提供商。采用 AGPL-3.0 许可，附论文引用。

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

- agent 以 Python 程序表达，self(...) 为模型调用
- agent 可向自身写入新方法并作为工具调用
- 每次模型/函数调用为可检查、分支与重放的图节点
- 支持 300+ 提供商与本地模型，多密钥自动切换

## 适用场景

- 用 Python 代码编写带分支与校验的工作流
- 在一个工作区里同时接入多个外部编码 agent
- 通过定时任务让 agent 常驻执行目标

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L57:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.
> L62:  Your other agents, too Claude Code, Codex, Gemini CLI, OpenCode, Goose and others answer in the same chats, on thi

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 385 --> 692
    line [415, 410, 411, 413, 419, 435, 443, 449, 454, 461, 465, 474, 482, 484, 487, 481, 482, 489, 568, 634, 652, 655, 663, 665, 667, 667]
```

2026-12-04 415 → 2027-01-02 667（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0c5bbc7a0116` · [字段定义](../../DATASET.md)*
