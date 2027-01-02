# StaysUp/agentbus

⭐ 806 · Go · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**给开发者统一管理多厂商编码 agent 的中间件网关**

以 Go 编写的跨厂商中间件，运行在用户已有的编码 agent（harness）与模型供应商之间：转发每次模型调用，记录发送内容、回复与成本，绘制 agent 间调用关系图。支持 agent 跨厂商互问任务与互相校验、向工作中的 agent 发消息、按计划或事件触发的自动化步骤，以及 API/MCP 工具接入。记录、密钥保存于本机数据目录；提供 control 与 runner 分离部署，支持 HTTPS 代理。源码构建不含 cockpit。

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

- 记录每次模型调用的完整请求、回复与成本
- 跨厂商 agent 互问：Claude 可向 Codex 等提问并回收答案
- 按计划/事件触发的自动化步骤与预置 GitHub 包
- 通过 API/MCP 工具服务器让外部助手调用 AgentBus

## 适用场景

- 在同一界面集中查看多个编码 agent 的会话与调用成本
- 让不同厂商的 agent 协作完成并互相审查代码改动
- 定时自动化处理仓库 PR 与 issue

## 场景标签

`编码 Agent` `LLM 可观测性` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 182 --> 862
    line [238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787, 789, 794, 795, 803, 806, 806]
```

2026-12-04 238 → 2027-01-02 806（+568）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8f20fd7b8141` · [字段定义](../../DATASET.md)*
