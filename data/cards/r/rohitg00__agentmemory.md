# rohitg00/agentmemory

⭐ 31,236 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**给 AI 编码 agent 提供跨会话持久记忆的本地服务器**

一个本地优先的记忆服务器：编码 agent 通过 hooks、MCP 或 REST 将决策保存到本地服务，其他会话可按 token 预算召回并回溯到来源会话；默认无独立数据库，关键词搜索与图检索结合，嵌入与外部重排为可选开关。提供 localhost 查看器（端口 3113）浏览记忆、会话回放与修订对比，附带 54 个 MCP 工具、REST API（端口 3111）与 TypeScript/Python/Go/Rust 跨语言示例。支持 20 余个 agent 客户端的接入指南，自报 LongMemEval-S 92.6% 等基准结果。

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

- 维护:`active` — 距上次 push 1.8 天,年发版 52,50 位贡献者
- 涨星:近 1 天 **+52**(自 20261016 起算)
- 安装:npm 包 `@agentmemory/agentmemory` 月下载 35,160
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 通过 MCP/hooks/REST 在本地服务器保存与召回 agent 决策，可回溯来源会话
- 本地优先：默认绑定 loopback、数据存于仓库外，无需独立数据库
- 54 个 MCP 工具、6 资源、3 prompts、18 skills，支持 skills/list 与 skills/get
- 可配置 EMBEDDING_PROVIDER=local 实现端侧嵌入推理

## 适用场景

- 在 Claude Code 保存项目决策，次日切换到 Codex 时召回
- 多 agent 团队共享同一项目记忆库
- 自托管持久化记忆并保留数据在本地

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Persistent, local-first memory for coding agents.
> L180: **MCP** lets an agent save and search on request. For **automatic capture**, enable the hooks or native plugin you
> L285:  Agents use hooks, MCP or REST to save decisions on one local server. Other sessions can recall them with sources.

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30707 --> 31263
    line [30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992, 31008, 31027, 31040, 31059, 31067, 31098, 31117, 31129, 31145, 31184, 31202, 31217, 31217]
```

2026-12-04 30,753 → 2027-01-02 31,217（+464）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a0de55ba17b9` · [字段定义](../../DATASET.md)*
