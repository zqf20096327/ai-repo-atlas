# Fzkuji/OpenProgram

⭐ 410 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 组织维护 · 中文 README

**面向开发者的开源 agent harness：用 Python 程序构建可自主编程的 agent**

OpenProgram 是一个开源 agent harness，agent 本身即 Python 程序：分支、重试与校验是普通代码，self(...) 是一次模型调用。agent 可向自身类写入新方法，下一轮即成为可调用工具；每次模型/函数调用是可检查、分支与重放的图节点。提供桌面 App、Web UI、终端 UI 与 CLI 四种界面，支持定时任务、后台操作计算机，以及从 Telegram、Discord、Slack、微信收发消息。以 AGPL-3.0 发布，附论文引用。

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

- agent 即 Python 程序，agent 可向自身写入新方法作为工具
- 每次模型/函数调用构成可检查、分支、重放的图
- 桌面 App/Web UI/终端 UI/CLI 四种界面与后台计算机操作
- 支持 300+ provider 与本地模型，多 key 限额自动切换

## 适用场景

- 用 Python 编写带分支、重试与校验的 LLM agent
- 在统一工作区里让多个 agent 长期运行定时任务
- 通过 Telegram/Slack/微信远程与常驻 agent 对话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L47:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.
> L54:  Any model 300+ providers and local models; several keys per provider, switched automatically at a limit.

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 17 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 260 --> 429
    line [274, 291, 314, 328, 342, 352, 354, 362, 366, 374, 384, 394, 403, 405, 411, 415, 410]
```

2026-11-15 274 → 2026-12-05 410（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `360e9e34779c` · [字段定义](../../DATASET.md)*
