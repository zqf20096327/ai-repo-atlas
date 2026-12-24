# getloopscale/loopzero

⭐ 8 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/getloopscale/loopzero) · [官网](https://getloopscale.com) · 组织维护

**构建 agent 产品的 TypeScript 全栈框架，含两个成品**

开源 TypeScript 全栈框架，用于构建 agent 产品：自建编码 agent、部署到聊天平台的助手，或内嵌 agent 的 Web 产品。包含 75 个包、43 家模型提供商接入、30 个聊天平台网关和 9 个部署目标（Node/Vercel/Cloudflare 等）。运行时提供工具调用、MCP、子代理、记忆、会话恢复与成本预算，工具可配置运行前人工审批。仓库附带两个成品：终端编码 agent LoopCode 和跨渠道个人助手 LoopClaw。要求 Node >= 22.19.0，需自行配置模型 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 75 个包、43 家模型提供商、30 个聊天平台网关
- 工具运行前审批卡与 guardrails 策略控制
- LoopCode 终端编码 agent：46 个斜杠命令、三种沙箱模式
- 生成的项目内置 AGENTS.md/CLAUDE.md，供编码 agent 读取构建

## 适用场景

- 为自己的业务搭建带审批流程的客服 agent
- 在 Telegram/Slack 等已有聊天渠道部署个人助手
- fork LoopCode 打造自有品牌和规则的编码 agent

## 场景标签

`Agent 框架` `编码 Agent` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5:  LoopZero is an open-source TypeScript framework for building agent products.
> L197: **The agent runtime.** Tools, MCP servers with OAuth, subagents, workflows, memory, cost budgets and session resum

## 星数曲线

```mermaid
xychart-beta
    title "getloopscale/loopzero 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 9
    line [4, 8, 8]
```

2026-12-21 4 → 2026-12-24 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5b83675b639f` · [字段定义](../../DATASET.md)*
