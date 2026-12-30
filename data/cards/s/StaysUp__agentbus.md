# StaysUp/agentbus

⭐ 803 · Go · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**为多厂商编码 agent 提供统一网关：记录每次模型调用与成本**

AgentBus 运行用户已有的编码 agent（Claude Code、Codex、Antigravity、OpenCode 或任何 OpenRouter 模型），位于它们与模型厂商之间，记录每一步模型调用的内容与成本。支持多个 agent 在同一会话中互相提问、派任务、检查工作，并实时展示调用关系图。提供 Copy 工作模式：agent 只能改动自己的副本，代码变更须经 Review 与 Apply 流程写入。本地运行，会话、调用记录与密钥保存在本机数据目录。支持 curl 安装脚本、Homebrew 与 go install 源码安装，暂不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录每次模型调用的完整内容与成本，并提供调用关系图
- 跨厂商 agent 互操作：Claude 可向 Codex 或任意 agent 提问、派任务、请求复核
- Copy 模式：agent 只改自己的副本，代码变更经 Review/Discard/Apply 流程
- 数据与密钥全部保存在本地；提供 MCP 工具服务器供外部助手接入

## 适用场景

- 统一管理多个厂商的编码 agent 并追踪模型调用成本
- 让 Claude 与 Codex 在同一会话中协作与互相检查代码
- 限制 agent 直接改动代码，通过审查流程控制变更落地
- 在多台机器上运行 agent 并统一记录

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L25: - **You see every model call** and what it cost: exactly what each model was sent, piece by piece,

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 22 --> 874
    line [93, 95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787, 789, 794, 795, 803]
```

2026-12-01 93 → 2026-12-30 803（+710）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a95efa4dd9ba` · [字段定义](../../DATASET.md)*
