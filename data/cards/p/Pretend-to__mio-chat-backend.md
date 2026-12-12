# Pretend-to/mio-chat-backend

⭐ 38 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Pretend-to/mio-chat-backend) · [官网](https://ai.krumio.com) · 个人维护 · 中文 README

**给开发者的自托管 Agent 运行时：多渠道接入与插件化智能体管理**

MioChat 是一个 Node.js 后端形式的 Agent 运行时，提供 Agent/Session/SubAgent 三级上下文模型、16 个生命周期 Hook 挂载点、MCP 与 Agent Skills 双标准工具接入、插件零停机热插拔、OneBot(QQ) 与微信 iLink 多渠道接入、定时任务与敏感工具二次确认挂起。内置 LiteLLM 动态模型同步、SQLite 持久化与可观测性仪表盘。通过 git clone + pnpm 安装运行，文档另列 Docker 部署；前端为独立仓库。模型无关，面向需要无人值守运行多智能体的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent/Session/SubAgent 三级上下文模型，子 Session 构成树并通过 RunGroup/Run 声明 DAG 依赖
- 16 个生命周期 Hook 挂载点，工具统一经带守卫的 MioFunction.run() 执行
- 兼容 Agent Skills（自动扫描 .claude/.cursor/.gemini）+ MCP 协议 + Native Tools
- 内置 9 个插件、43 个声明式工具、7 个 LLM 适配器与 5 个搜索适配器

## 适用场景

- 自托管一套可接 QQ/微信的 Agent 服务
- 让多个 Agent 在同一群聊中协作或交叉审核
- 配置 Cron 定时任务让 Agent 无人值守执行
- 对 Shell 等敏感工具调用做二次确认拦截

## 场景标签

`聊天机器人` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: 开源的、模型无关的 Agent 运行时：**Agent / Session / SubAgent 三级上下文模型**、V3 Hook 切面、MCP 与 Skills 双标准工具生态、多渠道接入，以及可无人值守长跑的定时自治。
> L68: - **三层生态深度融合**：全面兼容开放标准 **Agent Skills** 专家经验（自动扫描 `.claude/` / `.cursor/` / `.gemini/`）+ **MCP (Model Context Prot
> L169: |LLM 适配器实现|7|openai / openai-responses / anthropic / gemini / gemini-oauth / xai / agent-platform（内含多家 OpenAI 兼容厂商

## 星数曲线

```mermaid
xychart-beta
    title "Pretend-to/mio-chat-backend 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-13 38 → 2026-12-12 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `772409993a5b` · [字段定义](../../DATASET.md)*
