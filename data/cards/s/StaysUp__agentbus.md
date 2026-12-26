# StaysUp/agentbus

⭐ 795 · Go · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**跨厂商编码代理中间件：一个网关记录所有模型调用与成本**

以 Go 编写的本地网关，运行用户已有的编码代理（Claude Code、Codex、Antigravity、OpenCode 或任何 OpenRouter 模型），位于代理与模型厂商之间，记录每一步及每次模型调用的输入输出与成本。支持跨厂商代理互相提问、协作与校验；每个代理有 Direct/Copy 两种模式，Copy 模式下代码改动需经 Review/Apply 确认。需 macOS 或 Linux，Windows 暂不支持，依赖用户已安装的 claude/codex/agy/opencode 工具及其各自登录。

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

- 跨厂商代理互相提问、协作与检查工作，回答回到同一会话
- 记录每次模型调用的完整内容与成本，带实时调用关系图
- Copy 模式在独立副本中运行代理，代码经 Review/Apply 才落地
- API 以 OpenAPI 3.1 自描述，代理可将全部功能作为工具调用

## 适用场景

- 集中查看多个编码代理的每次模型调用与花费
- 让 Claude 与 Codex 等不同厂商代理协作完成同一任务
- 在代理改动落地前审查并应用或丢弃变更

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 16 --> 864
    line [86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787, 789, 794, 794]
```

2026-11-27 86 → 2026-12-26 794（+708）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `10411c418661` · [字段定义](../../DATASET.md)*
