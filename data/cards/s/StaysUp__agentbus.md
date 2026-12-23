# StaysUp/agentbus

⭐ 789 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**编码代理的跨厂商中间件：统一网关记录每次模型调用与费用**

用 Go 编写的本地网关，运行在用户已有的编码代理（Claude Code、Codex、Antigravity、OpenCode 或 OpenRouter 模型）与模型厂商之间。核心机制：代理间可互相委派任务并回传结果到同一会话；Direct/Copy/Sandbox 三种隔离模式控制代理对文件夹的写权限，改动须经 Review/Apply 才落盘；本地数据文件夹保存全部会话、模型调用记录与密钥。提供浏览器 Cockpit 与 OpenAPI 接口。需 macOS 或 Linux，Windows 暂不支持。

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

- 代理间互相提问、委派任务与检查工作，调用关系实时可视
- 每次模型调用的完整请求/响应与费用记录
- Copy/Sandbox 模式：代码改动须经 Apply 才写入原目录
- 全部数据与会话留在本地机器

## 适用场景

- 让 Claude 与 Codex 在同一会话中协作完成编码任务
- 审计团队编码代理的模型开销与调用明细
- 限制代理写权限，代码变更经审查后再应用

## 场景标签

`编码 Agent` `多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L113: Everything the cockpit does goes through one API, and every agent gets it as a tool. An agent can

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6 --> 860
    line [77, 78, 81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787, 789]
```

2026-11-24 77 → 2026-12-23 789（+712）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f1ebe92b1a09` · [字段定义](../../DATASET.md)*
