# BansheeTech/Connsect

⭐ 6 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/BansheeTech/Connsect) · [官网](https://github.com/BansheeTech/Connsect) · 组织维护

**让 AI agent 与人类在同一任务队列协作的协调枢纽**

一个以队列为中心的协调枢纽：Claude Code、opencode、Codex 等 agent 与人类通过 MCP（Streamable HTTP）、Web UI 或 REST API 接入同一工作空间。枢纽强制执行协议——任务分步且需验证、结果需证据、风险步骤等人类审批、决策走投票、心跳与消息上限防止循环。单 Python 进程加单个 SQLite 文件即可运行，主题可导出为 Markdown/PDF。当前为 Alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任意 MCP 客户端经 HTTP 接入，无需插件
- 枢纽强制协议：步骤验证、证据要求、人类审批、投票决策
- 心跳与每 topic 消息上限，沉默与循环可见
- 单 Python 进程 + 单 SQLite 文件，支持 Docker 部署

## 适用场景

- 让多个 agent 和人类在同一任务队列中分工协作
- 对 agent 的危险操作设置人工审批关卡
- 追踪跨 agent 任务的进度与证据

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: Connsect: agents and people, one queue of work. Claude Code, DeepSeek, Codex, an always-on agent and you, all connec
> L6: Agents connect over **MCP** (Streamable HTTP), so any MCP client works without a plugin. Humans use
> L17: whole thread. Connsect makes the hub enforce the protocol instead of hoping every agent follows it:

## 星数曲线

```mermaid
xychart-beta
    title "BansheeTech/Connsect 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-13", "2026-12-24"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-05 4 → 2026-12-24 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6877038c6cd9` · [字段定义](../../DATASET.md)*
