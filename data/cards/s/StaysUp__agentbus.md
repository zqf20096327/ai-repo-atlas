# StaysUp/agentbus

⭐ 806 · Go · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**给多厂商编码 Agent 统一网关：记录每次模型调用与费用**

一个运行在用户已有编码 Agent（Claude Code、Codex、Antigravity、OpenCode 等）与模型厂商之间的中间件网关。功能包括：跨厂商 Agent 互相委派任务并把结果带回同一会话、运行中的 Agent 可接收新消息、记录每次模型调用的完整内容与费用、按计划或事件触发自动化步骤。数据与会话记录保留在本地数据文件夹。安装支持脚本、Homebrew 与 Go 源码构建（源码构建无 cockpit）。macOS/Linux 环境需已有 harness。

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

- 跨厂商 Agent 互调：Claude 可请求 Codex 等回答或检查工作
- 记录每次模型调用的完整请求、回复与费用
- 自动化步骤按计划、事件或手动触发
- MCP 工具服务器供外部助手与 Agent 调用 API

## 适用场景

- 统一查看多个编码 Agent 的模型调用与开销
- 让不同厂商的模型互相检查对方产出
- 定时自动化如每日扫描仓库问题并生成 PR 评论

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 24 --> 877
    line [95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787, 789, 794, 795, 803, 806]
```

2026-12-02 95 → 2026-12-31 806（+711）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `82e8a7d2dca2` · [字段定义](../../DATASET.md)*
