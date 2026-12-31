# open-source-cloud/fuse

⭐ 10 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/open-source-cloud/fuse) · [官网](https://docs.uranus.com.br/fuse/) · 组织维护

**开源 Go 工作流引擎：步骤编排、重试、人工审批与 AI 代理**

以 JSON 描述步骤的工作流引擎：按顺序或并行执行步骤、失败自动重试、在需要审批处等待人工确认，并记录每步的输入输出；接入数据库后可在重启后从断点恢复。人和系统与 AI 代理通过同一 HTTP API 驱动流程。支持条件、循环、嵌套工作流，可通过邮件或 WhatsApp 发起最长 30 天的审批等待，支持定时、webhook、队列等自动触发，运行于 Docker 与 Kubernetes。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 定义步骤的工作流编排：顺序/并行执行、重试、超时、嵌套工作流
- 每步输入输出的完整追踪（trace）与断点恢复
- 人工审批环节：邮件或 WhatsApp 通知，最长等待 30 天
- AI 步骤：聊天、带工具的代理、数据抽取；内置 MCP server

## 适用场景

- 把多步骤业务流程写成可重试、可追溯的工作流
- 流程中插入人工审批等待环节
- 在工作流中调用 AI 代理完成聊天或数据抽取步骤

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The open-source workflow engine that keeps track of every step.
> L67: - **AI steps**: chat, agents with tools, and data extraction, from the provider you choose.

## 星数曲线

```mermaid
xychart-beta
    title "open-source-cloud/fuse 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d803e5514594` · [字段定义](../../DATASET.md)*
