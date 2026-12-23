# agno-agi/agno

⭐ 43,583 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/agno-agi/agno) · [官网](https://docs.agno.com) · 组织维护

**给企业构建和运行主动型 agent 的云平台**

Agno 是一个 proactive agent 平台：用户为 agent 设定目标（如修复 issue、同步文档），平台监控 GitHub、Slack 等来源，调度 coding agent、自定义 agent、多 agent 团队与工作流完成工作。平台部署在用户自己的云环境中，通过角色与服务账户控制访问。组成包括 Python SDK、AgentOS 运行时（API/MCP/Slack 接入）、Super Agent、CompanyOS 与 Control Plane（审计追踪与权限管理）。提供多种云的 Docker 模板启动，Apache 2.0 许可，含可关闭的遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 100,441 位贡献者
- 涨星:近 1 天 **+15**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:WEB · 协议:MCP

## 能力要点

- 监控 GitHub/Slack 等来源并自动调度 agent 执行任务
- Agno SDK 用 Python 构建 agent、团队与工作流
- 平台运行在用户自有云，代码与数据归用户所有
- Control Plane 提供会话追踪、审批与权限管理

## 适用场景

- 自动处理 GitHub 上报告的 bug
- 让 agent 把客户问题转成帮助文档并保持文档同步
- 在自有云中向产品嵌入 agent API

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Agno is a proactive agent platform. Give your agents goals like "fix issues reported in #bugs", "keep our docs in s
> L42: |AgentOS|Run agents in your cloud. Embed them in your product through the API, connect Claude and ChatGPT over MCP 

## 星数曲线

```mermaid
xychart-beta
    title "agno-agi/agno 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 43228 --> 43615
    line [43260, 43273, 43304, 43316, 43325, 43329, 43334, 43347, 43361, 43377, 43393, 43399, 43411, 43423, 43446, 43459, 43467, 43478, 43494, 43507, 43521, 43537, 43548, 43554, 43560, 43575, 43583]
```

2026-11-24 43,260 → 2026-12-23 43,583（+323）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `af96cb6c342b` · [字段定义](../../DATASET.md)*
