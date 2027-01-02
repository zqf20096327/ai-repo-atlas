# 28naem-del/mnemosyne

⭐ 172 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/28naem-del/mnemosyne) · [官网](https://mnemosy.ai) · 个人维护

**给 AI agent 提供本地 SQLite 文件形式可审计长期记忆的 MCP 服务器**

本地优先的 agent 记忆层：单 SQLite 文件保存 agent 学到的记录及其来源与信任级别，通过 MCP、TypeScript SDK、CLI 或 HTTP 提供给宿主。支持修正传播——源被更正后依赖它的记忆被退役；bisect 可定位把正确结果挤出检索的记录；3.0 增加推断依赖提案、投毒门控与可回滚的整合签名。本地引擎无需模型 API key、数据库服务器或 Docker，需 Node.js ≥22.16。npm 包名 mnemosy-ai，与 Python 的 mnemosyne-memory 为不同项目。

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

- 每条记忆带来源与信任级别，被替代版本可回查
- 修正通过推断依赖传播到未显式关联的过程与技能
- bisect 定位影响检索结果的记录，重放确定性可复现
- MCP 接入 Claude Code、Cursor、Codex，另有 SDK/CLI/HTTP

## 适用场景

- 给 Claude Code/Cursor 等 agent 挂接跨会话长期记忆
- 要求记忆可审计、可重放、可追溯来源的团队
- 需要在无网络、无 API key 环境本地运行记忆层

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: MCP server
> L23: **Mnemosyne is local-first, long-term memory for AI agents: one SQLite file that keeps what an agent learned togeth
> L28: - **Any host.** MCP for Claude Code, Cursor and Codex; a TypeScript SDK; a CLI; and authenticated HTTP with a Pytho

## 星数曲线

```mermaid
xychart-beta
    title "28naem-del/mnemosyne 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 161 --> 173
    line [162, 164, 166, 168, 170, 171, 172, 172]
```

2026-12-04 162 → 2027-01-02 172（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `0c8159eaed27` · [字段定义](../../DATASET.md)*
