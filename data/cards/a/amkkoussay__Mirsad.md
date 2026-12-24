# amkkoussay/Mirsad

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/amkkoussay/Mirsad) · 个人维护 · 中文 README

**给多个 AI agent 提供共享记忆的本地 MCP 服务器**

基于 MCP 的共享记忆服务器：所有 MCP 客户端（Claude、ChatGPT 等）读写同一个本地 SQLite 文件。核心机制包括双时态事实（更新作废不删除）、以一等单元存储决策及其理由与证据、跨 agent 冲突进入队列由所有者裁决而非机器自动胜出。写入路径无 LLM，确定性存储，无需 API key 或外部服务。提供 19 个 MCP 工具与实时图查看器，支持 stdio 与 HTTP 两种传输方式；作者明确说明单 agent 单仓库场景下它不带来额外收益。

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

## 能力要点

- 双时态事实：可查询"当时什么是真的"，作废不删除
- 决策为一等单元：理由、证据、被否方案、结果可经 why 查询追溯
- 跨 agent 冲突队列由所有者裁决，机器版本不因后到而自动胜出
- 单 SQLite 文件、零外部服务、零 API key，写入路径无 LLM

## 适用场景

- 多个 agent/客户端在没有共享仓库的同一项目上协作时共享记忆
- 聊天中做出的决策需要落到项目记录并可追溯原因
- 长期项目中避免会话反复重新决定已定问题

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **MIRSAD** is a shared memory server for AI agents over MCP: one local
> L50: MIRSAD is a **shared memory server for AI agents**, built on the
> L84: - **Zero LLM in the write path** — deterministic storage on a single

## 星数曲线

```mermaid
xychart-beta
    title "amkkoussay/Mirsad 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-21 29 → 2026-12-24 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b865dfdd27f7` · [字段定义](../../DATASET.md)*
