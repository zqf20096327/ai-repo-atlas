# outerbounds/metaflowbot

⭐ 29 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/outerbounds/metaflowbot) · 组织维护

**给 Metaflow 用户的 Slack 机器人：随时监控训练运行**

Metaflowbot 是一个 Slack 机器人，用于查询和监控 Metaflow 的历史与进行中的 Run：通过频道邀请或私信与机器人交互，用自然语言命令 inspect 指定 Flow、特定 Run 实例或某人最近的运行。它只是一个 Python 进程，外部依赖少，无需数据库，安全面限于一组窄范围的 Slack 调用；开发时可在任意工作站运行，生产部署提供 AWS CloudFormation 模板自动化部署，支持自定义扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Slack 移动端随时监控长时间训练运行
- 支持频道邀请与私信两种交互方式
- 无需数据库，仅一个 Python 进程，外部依赖少
- 提供 AWS CloudFormation 模板用于生产部署

## 适用场景

- 在手机 Slack 上跟踪持续数小时的训练运行
- 按 Flow、Run 实例、标签或用户查询运行状态
- 在自己的部署中加入自定义动作

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: # Metaflowbot - Slack Bot for your Metaflow flows!
> L3: Metaflowbot makes it fun and easy to monitor your Metaflow runs, past and present. Imagine starting a training run t

## 星数曲线

```mermaid
xychart-beta
    title "outerbounds/metaflowbot 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-04 29 → 2026-12-10 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b5645ea44724` · [字段定义](../../DATASET.md)*
