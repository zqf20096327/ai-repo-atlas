# simstudioai/sim

⭐ 30,367 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/simstudioai/sim) · [官网](https://www.sim.ai) · 组织维护

**将企业工作流转化为后台 AI agent 的平台**

Sim 把公司流程转成可自主运行的后台 agent：每个团队有独立的 workspace 管理 agent、表格与文件，全部流程沉淀为知识图谱供 agent 使用；提供 280+ 集成（5,900+ 动作、550+ 触发器）、可视化构建器与代码编辑两种方式。运行层面支持持久化执行（人工审批块、最长 30 天的等待块、基于工具历史的重试续跑），并记录每次运行的模型与工具调用链路，异常时告警。可通过 Cloud、npx 自托管或 macOS 桌面应用使用；企业级治理功能需 Enterprise 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,53 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 安装:npm 包 `sim-setup` 月下载 16,587
- 平台:MACOS · 协议:OLLAMA

## 能力要点

- 280+ 集成，覆盖 Slack、Salesforce、Notion、Gmail 等，另支持 MCP 与 HTTP
- 持久化执行：人工审批无超时暂停、Wait 块最长 30 天、工具历史驱动的重试续跑
- 全程可观测：追踪每次运行的模型调用、工具调用、输入输出并告警
- Sim Desktop 赋予 agent 浏览器、终端与授权文件夹以操作无 API 的系统

## 适用场景

- 自然语言描述让线索自动富化并通知销售群
- 每周一自动汇总 Zendesk 工单按主题发布
- Salesforce 成交后自动在 Linear 创建入职项目

## 场景标签

`工作流自动化` `LLM 可观测性` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Sim: Translate company workflows into background agents. 280+ integrations, durable execution, and observability.
> L55: Sim builds each one as a workflow that you can change in the visual builder or in code.
> L86: Connect Claude Code, Codex, Claude or any MCP client to Sim Cloud at `https://mcp.sim.ai/mcp`. Your agent can run a

## 星数曲线

```mermaid
xychart-beta
    title "simstudioai/sim 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30178 --> 30377
    line [30194, 30207, 30220, 30225, 30230, 30237, 30249, 30252, 30255, 30257, 30259, 30266, 30274, 30293, 30304, 30310, 30312, 30313, 30318, 30319, 30328, 30325, 30333, 30335, 30339, 30337, 30361]
```

2026-11-25 30,194 → 2026-12-24 30,361（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ef8fa1d813da` · [字段定义](../../DATASET.md)*
