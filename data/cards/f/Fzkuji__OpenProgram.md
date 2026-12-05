# Fzkuji/OpenProgram

⭐ 410 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 个人维护 · 中文 README

**面向开发者的 Agent 编排框架：Agent 即 Python 程序，可自编程构建应用**

开源 agent harness，将 agent 定义为 Python 程序：分支、重试与校验为普通代码，self(...) 触发模型调用，agent 可向自身类写入新方法作为后续可调用工具。每次模型/函数调用是图上可检查、分支与重放的节点。支持桌面 App、Web UI、终端 UI 与 CLI 四种界面，可操作桌面应用、浏览器页面与远程 VM，内置定时任务与 Telegram/Discord/Slack/WeChat 消息接入。macOS/Linux/Windows 提供安装脚本与桌面安装包，许可证为 AGPL-3.0。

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

- Agent 即 Python 程序，self(...) 为模型调用入口
- Agent 可向自身类写入新方法，下一轮成为可调用工具
- 300+ 模型提供方与本地模型，多 key 自动切换
- 图结构会话：每步可检查、分支与重放

## 适用场景

- 用 LLM 构建工作流、内置 AI 的小型应用与完整应用
- 在桌面/网页/终端工作区中运行常驻定时 agent
- 让 agent 在后台操作桌面应用、浏览器与远程 VM
- 通过 Telegram/Slack 等聊天渠道与 agent 交互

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1d33947e8fd4` · [字段定义](../../DATASET.md)*
