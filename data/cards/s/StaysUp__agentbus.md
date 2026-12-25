# StaysUp/agentbus

⭐ 794 · Go · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**给编码 agent 的跨厂商网关：记录每次模型调用与成本**

AgentBus 是一个本地运行的中间件/网关，位于用户已有的编码 agent（Claude Code、Codex、Antigravity、OpenCode 或任意 OpenRouter 模型）与模型厂商之间，记录每一步模型调用的完整请求、回复与成本。支持 agent 之间互发消息与委派任务（如 Claude 调 Codex 检查工作），提供 Direct/Copy/Sandbox 三种信任模式控制 agent 对文件夹的写入权限，改动经 Review 后 Apply。数据与密钥保存在本机。提供 cockpit 界面、OpenAPI 合约与 systemd 多机 runner。限制：不支持 Windows；Ubuntu 24.04 需额外 AppArmor profile。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录每次模型调用的完整请求、回复与成本
- 跨厂商 agent 协作：同一会话内 agent 可互相提问、委派任务与检查工作
- Direct/Copy/Sandbox 三模式控制 agent 写入权限，代码改动经 Review/Apply
- cockpit 与 API 随安装附带，多机 runner 可用 systemd 常驻

## 适用场景

- 集中查看多个编码 agent 的模型调用与开销
- 让不同厂商的 agent 在同一会话中协作与互检
- 用 Copy/Sandbox 模式让 agent 改动不直接落盘、可控回滚

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L113: Everything the cockpit does goes through one API, and every agent gets it as a tool. An agent can

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10 --> 865
    line [81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787, 789, 794, 794]
```

2026-11-26 81 → 2026-12-25 794（+713）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `892187a24072` · [字段定义](../../DATASET.md)*
