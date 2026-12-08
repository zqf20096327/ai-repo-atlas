# simstudioai/sim

⭐ 30,274 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/simstudioai/sim) · [官网](https://www.sim.ai) · 组织维护

**给开发/运营者的可视化 AI agent 构建与部署工作台**

Sim 提供一个协作工作区，用于可视化、对话式或代码方式构建 AI agent 与工作流，并部署、监控其运行。支持接入 280+ 集成（5,800+ 操作、530+ 触发器）与主流 LLM，内置数据库表、文件存储与知识库供 agent 查询；提供运行日志、调度与权限管理，企业计划含 SSO、SCIM、审计日志等治理功能。可云端使用（sim.ai）、npx 自托管或下载 macOS 桌面版，并暴露 MCP server 供 Claude/Codex 等客户端管理工作流。企业治理控制仅限 Sim Cloud 的 Enterprise 计划。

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

- 可视化/对话/代码三种方式构建 agent 与工作流
- 280+ 集成（5,800+ 操作、530+ 触发器）与主流 LLM 接入
- MCP server 支持 Claude、Claude Code、Codex 等客户端管理工作区与工作流
- 云端、自托管（npx sim-setup + Docker Compose）与 macOS 桌面版三种部署形态

## 适用场景

- 用低代码画布搭建自动化 AI 工作流并监控运行
- 为 agent 接入 Slack、Notion、Salesforce、数据库等外部服务
- 团队共享知识库与表格数据作为 agent 的记忆来源
- 通过 MCP 让编码代理代为部署和管理工作流

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13:  A workspace to build, deploy and manage AI agents and workflows.
> L39: - Build agents visually, conversationally, or with code
> L80: `npx sim-setup` needs Node.js 20+ and Docker. It writes a `sim/` directory with the Compose file and a generated `.

## 星数曲线

```mermaid
xychart-beta
    title "simstudioai/sim 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 30061 --> 30284
    line [30079, 30119, 30121, 30132, 30133, 30138, 30143, 30147, 30153, 30159, 30163, 30167, 30173, 30185, 30194, 30207, 30220, 30225, 30230, 30237, 30249, 30252, 30255, 30257, 30259, 30266, 30266]
```

2026-11-08 30,079 → 2026-12-08 30,266（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4909101d6793` · [字段定义](../../DATASET.md)*
