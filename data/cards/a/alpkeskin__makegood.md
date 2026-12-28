# alpkeskin/makegood

⭐ 9 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/alpkeskin/makegood) · [官网](https://www.alpkeskin.com/writing/ai-agent-api-call-dies-halfway) · 个人维护

**为 AI agent 的外部操作提供事务、补偿与审批的自托管服务器**

makegood 是一个运行在 AI agent 与其调用的 API/MCP 服务之间的自托管服务器（Go 编写）。它把 agent 的多个外部动作作为一个事务执行：动作发生前先写入记录，agent 中断后能查找结果避免重复执行，失败步骤按逆序补偿，超限额动作等待人工审批，并提供审计页面与审计日志。操作目录由用户用 YAML 描述，每个操作可自动导出为 MCP 工具。README 说明了限制：无法保证所有服务的 exactly-once 效果、补偿不是真正的回滚、不能监管绕过它的调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将 agent 的多个外部动作作为事务运行，支持安全重试与幂等查找
- 失败步骤按逆序补偿（saga），无主事务在 15 分钟静默后按失败结算
- 人工审批：超限额操作在浏览器或命令行批准，可推送 Slack 通知
- 操作目录可从 MCP server 导入生成，每个操作自动成为 MCP 工具

## 适用场景

- 让 agent 创建服务器/发邮件/退款等真实操作时，防止中断后重复执行
- 对高风险操作（如大额退款）设置人工审批流程
- 为 agent 的外部操作保留审计日志，追踪已完成与已回滚的事务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4:  An open-source server between AI agents and the systems they change.
> L16:  Agents reach your APIs through makegood. A new server whose reply was lost is looked up, found, and not created tw
> L92: **3. Connect your agent.** Each operation becomes an MCP tool:

## 星数曲线

```mermaid
xychart-beta
    title "alpkeskin/makegood 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 10
    line [3, 4, 7, 9, 9]
```

2026-12-21 3 → 2026-12-28 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fdba040fc574` · [字段定义](../../DATASET.md)*
