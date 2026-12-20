# StaysUp/agentbus

⭐ 777 · Go · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**给编码 agent 的跨厂商中间件：集中记录每次模型调用与成本**

用 Go 编写的中间件网关，位于既有编码 agent（Claude Code、Codex、Antigravity、OpenCode 或任何 OpenRouter 模型）与模型厂商之间，记录每一步、每次模型调用的完整内容与成本。提供跨 agent 协作（一个 agent 可向另一厂商的 agent 提问或委派任务）、对忙碌中的 agent 发消息、Direct/Copy/Sandbox 三种信任模式、Review 后 Apply 的变更落盘机制，以及通过 API 让 agent 自身管理会话。数据全部留在本机；目前不支持 Windows。许可为限制商用转售，每个发布两年后转 Apache 2.0。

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

- 跨厂商 agent 互相提问/委派/检查工作，结果回到同一会话
- 记录每次模型调用的逐段内容与成本，实时展示调用关系图
- Direct/Copy/Sandbox 模式与 Review-Apply/Discard 的代码变更边界
- cockpit 与统一 API（OpenAPI 3.1 自描述），agent 可作为工具调用

## 适用场景

- 让不同厂商的编码 agent 在一个会话里协作并互相检查
- 集中查看团队/个人所有 agent 的模型调用记录与开销
- 在受控沙箱中让 agent 修改代码副本，审核后再 Apply

## 场景标签

`LLM 可观测性` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L113: Everything the cockpit does goes through one API, and every agent gets it as a tool. An agent can

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 22 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1 --> 847
    line [71, 75, 77, 78, 81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777]
```

2026-11-21 71 → 2026-12-20 777（+706）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1bc0652a9f47` · [字段定义](../../DATASET.md)*
