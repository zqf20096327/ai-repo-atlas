# memcode-ai/memcode

⭐ 23 · Go · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/memcode-ai/memcode) · [官网](https://memcode.ai/docs) · 组织维护

**带持久仓库记忆的终端编程 Agent 与自托管网关**

单个 Go 二进制提供两种形态：Code 是终端交互式编程 Agent，保存仓库的持久模型（子系统、历史尝试、用户偏好）到 .memcode；Agents 是自托管网关，通过 12 个消息渠道（Telegram/Slack/Email 等）收发任务，并支持按计划自主运行、暂停询问的无人值守 Agent。支持 /plan 规划、子代理并行、MCP、技能与钩子，通过环境变量或 memcode 账号接入任意 OpenAI 兼容后端。许可为专有。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仓库级持久记忆（.memcode 目录，随仓库共享给团队）
- 12 个消息渠道的自托管 Agent 网关，含语音与配对准入
- 自主运行策略门控：哈希预批授权、动作日志、可暂停提问
- 支持 /plan 先规划后执行、子代理与后台任务

## 适用场景

- 让 Agent 记住仓库上下文，跨会话继续上次的开发工作
- 在 Telegram/Slack 等聊天工具里远程派发和跟进编码任务
- 给 Agent 设定长期目标（如依赖更新、安全告警分诊）让其定时自主执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: One Go binary, two ways to run it. **Code** is the interactive agent in your terminal. **Agents** is the same binar
> L21: Run `memcode` in a repo and you get a full terminal coding agent.
> L159: The CLI is the agent: all model selection, escalation, and recovery run client-side; every backend is a plain serv

## 星数曲线

```mermaid
xychart-beta
    title "memcode-ai/memcode 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-17", "2026-12-20", "2026-12-27"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-28 20 → 2026-12-27 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `615fc66d9946` · [字段定义](../../DATASET.md)*
