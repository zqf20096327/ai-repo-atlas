# MiniMax-AI/OpenAgentCore

⭐ 421 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/MiniMax-AI/OpenAgentCore) · [官网](https://openagentcore.dev/) · 组织维护 · 中文 README

**在自有机器上运行 AI agent 的开源基础设施**

以 Go 编写的自托管 agent 运行平台：定义一次 agent 后，在长会话中调用工具并在独立沙箱内工作。状态保存在事件日志中，runner 无状态可水平扩展；每个会话有独立 CPU/内存配置的沙箱；会话可拆分给多个 sub-agent 分布到不同节点执行。模型、harness、沙箱与 MCP server 均可插拔。提供 Console 控制台、oac 命令行客户端，文档覆盖凭证管理、模板、Feishu/Lark 集成、共享记忆 PowerContext 与多种部署模式。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无状态 runner + 事件日志的会话状态设计，节点故障后可续跑
- 每会话独立沙箱，CPU/内存按环境配置
- 会话拆分给 sub-agent，跨节点分布式执行
- 模型、harness、沙箱、MCP server 均可插拔

## 适用场景

- 在自有服务器上自托管运行 AI agent
- 为团队搭建可扩展的 agent 会话平台
- 通过 oac CLI 或 Feishu/Lark 与 agent 交互

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Open-source, scalable infrastructure to run AI agents on your own machines. Define an agent once, then run it in lon
> L15: - **Scale out.** Runners are stateless: session state lives in one event log. Add nodes as load grows. When a runne
> L18: - **Pluggable.** Bring any model, harness, sandbox or MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/OpenAgentCore 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 351 --> 427
    line [357, 358, 360, 361, 362, 365, 366, 367, 372, 374, 375, 379, 390, 398, 402, 403, 404, 405, 406, 407, 419, 421, 421]
```

2026-12-03 357 → 2027-01-01 421（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `538e3d5ffe8d` · [字段定义](../../DATASET.md)*
