# StaysUp/agentbus

⭐ 794 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**编码 agent 的跨厂商中间件：统一记录模型调用与会话开销**

用 Go 编写的本地网关，运行用户已有的编码 agent（Claude Code、Codex、Antigravity、OpenCode 或任意 OpenRouter 模型），位于 agent 与模型厂商之间并记录每一步调用及其成本。提供 cockpit 界面管理会话，agent 之间可互相提问与审阅；支持 Direct/Copy/Sandbox 三种目录信任模式，代码变更须经 Review/Apply 流程；数据与密钥保存在本机。安装方式为脚本、Homebrew 或 Go 源码编译；暂不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨厂商统一网关：Claude Code、Codex、OpenCode 及任意 OpenRouter 模型
- 记录每次模型调用的完整请求、回复与成本
- Direct/Copy/Sandbox 模式与 Review/Apply 变更控制
- agent 可通过统一 API 互相调用、审阅与管理会话

## 适用场景

- 让不同厂商的编码 agent 在同一会话中协作
- 审计团队使用编码 agent 时的模型调用与成本
- 限制 agent 对本地代码目录的写入权限

## 场景标签

`编码 Agent` `LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L25: - **You see every model call** and what it cost: exactly what each model was sent, piece by piece,

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7 --> 865
    line [78, 81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787, 789, 794]
```

2026-11-25 78 → 2026-12-24 794（+716）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7709196a0806` · [字段定义](../../DATASET.md)*
