# CaviraOSS/LongMemory

⭐ 4,663 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**为 LLM 应用与 agent 提供本地持久化记忆存储引擎**

面向 LLM 应用与自主 agent 的认知记忆引擎：基于 SQLite 的本地优先持久化存储，记录内容、来源与时间线，支持严格/历史/联想/接地/多语言五种召回模式，并带有界衰减与生命周期管理。以单一 TypeScript 引擎提供 npm 库、CLI、HTTP 服务、MCP 服务器、仪表盘与 VS Code 扩展六种形态，通过 connect 命令一键写入 40+ AI 工具的 MCP 配置。Python SDK 为零依赖 HTTP 客户端；普通召回不调用模型，可选的 evidence 回答适配器最多一次模型调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 本地持久化，内存使用无需服务或外部数据库
- MCP 集成目录覆盖 AI 助手、IDE、自动化与框架等 40+ 宿主
- 时间真相（记录时间与有效时间分离）与不可变内容、来源可追溯
- connect 命令自动写入宿主 MCP 配置，凭证不进配置文件

## 适用场景

- 让 AI 编码助手跨会话记住项目决策与架构历史
- 团队共享持久记忆空间，所有成员与助手看到同一份记忆
- 召回需要带来源、权限与 token 预算约束的知识上下文
- 在 n8n/Dify 等自动化流程中接入受治理的记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L132: LongMemory connects to your entire AI stack through **Model Context Protocol (MCP)**, the open standard for agent-
> L38: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4605 --> 4670
    line [4610, 4613, 4612, 4614, 4616, 4622, 4625, 4626, 4629, 4630, 4631, 4634, 4640, 4645, 4647, 4652, 4654, 4656, 4655, 4656, 4659, 4661, 4664, 4665, 4665]
```

2026-12-04 4,610 → 2027-01-02 4,665（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `21f9f4cc14dc` · [字段定义](../../DATASET.md)*
