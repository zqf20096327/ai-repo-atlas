# Fzkuji/OpenProgram

⭐ 411 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 个人维护 · 中文 README

**以 Python 程序形式构建 agent 的开源 harness 框架**

OpenProgram 是一个开源 agent harness：agent 以 Python 程序形式编写，模型调用通过 self(...) 完成，分支、重试与校验以普通代码表达；agent 可在运行中向自身类写入新方法作为后续可调用的工具。每次模型与函数调用记录为图节点，可检查、分支和回放。提供桌面 App、Web UI、终端 UI 与 CLI 四种形态，支持定时任务、后台计算机操作，以及经 Telegram/Discord/Slack/WeChat 对话。采用 AGPL-3.0 许可。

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

- agent 以 Python 程序编写，self(...) 为模型调用
- agent 可向自身类写入新方法并在下一轮作为工具调用
- 每次模型/函数调用为可检查、分支与回放的图节点
- 支持 300+ providers 与本地模型，单 provider 多 key 自动切换

## 适用场景

- 用 Python 代码定义带分支与校验的 agent 工作流
- 在桌面/网页/CLI 工作区中并排管理聊天、文件与终端
- 通过 Telegram、Slack 等渠道持续运行定时与长期任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L47:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.
> L54:  Any model 300+ providers and local models; several keys per provider, switched automatically at a limit.

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 18 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 260 --> 429
    line [274, 291, 314, 328, 342, 352, 354, 362, 366, 374, 384, 394, 403, 405, 411, 415, 410, 411]
```

2026-11-15 274 → 2026-12-06 411（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `31833fab82e3` · [字段定义](../../DATASET.md)*
