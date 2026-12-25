# RohiRIK/OpenLtm

⭐ 32 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/RohiRIK/OpenLtm) · 个人维护

**给多编码 Agent 提供共享本地长期记忆的插件**

以 Claude Code 插件与 MCP 服务器形式提供的长期记忆层：Agent 通过 learn 工具写入决策与约定到本地 SQLite 数据库，会话启动时注入项目上下文与记忆索引，每次提示词注入最多 5 条相关记忆，recall 工具按查询检索；支持跨 Claude Code、OpenCode、Pi、OpenClaw、Hermes 共享同一记忆文件，并有记忆淡忘、变更标记与浏览器查看等维护机制。检索默认按词匹配，可不依赖任何模型；语义搜索与云同步为可选开关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 存储，无账号无遥测
- 多 Agent 共享同一记忆文件（Claude Code/OpenCode/Pi/OpenClaw/Hermes）
- 每次提示注入最多 5 条相关记忆，记忆索引约 2 KB 起步
- 记忆淡忘、文件变更标记与备份恢复

## 适用场景

- 让多个编码 Agent 共享同一份项目决策与约定记忆
- 在会话间保留并检索项目踩坑记录
- CI 或 shell 中按查询检索已存记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **One memory for all your coding agents. Claude Code, OpenCode, Pi, OpenClaw and Hermes can share what you teach the
> L42: - **Any MCP host**: `bunx @rohirik/openltm-core mcp-serve`
> L50: - **Stays on your machine.** Your memories live in one local SQLite database, with no account and no telemetry. Opt

## 星数曲线

```mermaid
xychart-beta
    title "RohiRIK/OpenLtm 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-10", "2026-12-25"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-26 30 → 2026-12-25 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f9738581a431` · [字段定义](../../DATASET.md)*
