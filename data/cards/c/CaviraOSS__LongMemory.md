# CaviraOSS/LongMemory

⭐ 4,664 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**为 LLM 应用与 agent 提供本地持久化、带治理的记忆存储**

以 TypeScript 引擎实现的认知记忆引擎，面向 LLM 应用与自主 agent：SQLite 本地优先存储，记录内容、来源与时间真值，提供严格/历史/关联/接地/多语言五种召回模式，带衰减、强化与压缩的生命周期管理。通过 npm 库、CLI、HTTP 服务、MCP 服务器、dashboard 与 VS Code 扩展多种形态运行，并提供 Python HTTP SDK；connect 命令可自动写入各 MCP host 的配置文件。模型本身保持无状态，不内置模型调用，证据回答适配器最多一次模型调用。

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

- SQLite 本地存储，无需外部数据库即可内存运行
- 时间真值分离、不可变记忆与来源溯源（explain 命令）
- 五种召回模式与 token 预算约束的上下文输出
- connect 命令一键写入 40+ MCP host 配置

## 适用场景

- 让 Claude Code/Cursor 等编码助手跨会话记住项目决策与架构
- 团队共享记忆空间避免成员间知识孤岛
- 为 agent 记忆提供带审计与权限治理的存储层
- 需要新旧事实替代链与时间历史的记忆场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L38: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code
> L132: LongMemory connects to your entire AI stack through **Model Context Protocol (MCP)**, the open standard for agent-

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4597 --> 4670
    line [4603, 4606, 4610, 4613, 4612, 4614, 4616, 4622, 4625, 4626, 4629, 4630, 4631, 4634, 4640, 4645, 4647, 4652, 4654, 4656, 4655, 4656, 4659, 4661, 4664]
```

2026-12-02 4,603 → 2026-12-31 4,664（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cbced1e9d29c` · [字段定义](../../DATASET.md)*
