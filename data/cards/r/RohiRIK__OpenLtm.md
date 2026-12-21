# RohiRIK/OpenLtm

⭐ 32 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/RohiRIK/OpenLtm) · 个人维护

**给 Claude Code 等 AI 编码代理提供本地长期记忆的插件**

以本地 SQLite 数据库存储记忆的插件：通过 learn 工具写入决策、约定与注意事项，会话结束时由 janitor 整理，下次会话注入项目上下文并在每次 prompt 中附上最多 5 条相关记忆，recall 工具支持查询。以 Claude Code 插件形式安装，hooks 自动接线，也支持 OpenCode、Pi、OpenClaw、Hermes 及任意 MCP host 共享同一记忆文件。无账号、无遥测，语义搜索需自行启用本地 embedding 服务。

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

- 记忆存于单一本地 SQLite 数据库，无账号无遥测
- 支持 Claude Code、OpenCode、Pi、OpenClaw、Hermes 与任意 MCP host 共享同一记忆
- Claude Code 中每次 prompt 自动注入最多 5 条相关记忆
- 不重要的记忆随时间衰减，文件关联记忆在提交变更时被标记，并提供浏览器视图复核

## 适用场景

- 让编码代理在新会话中记住上次的决策与项目约定
- 多个代理工具之间共享同一份项目记忆
- 在 shell、cron 或 CI 中用命令行查询记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Long-term memory for AI coding agents. Your memories live in one local SQLite database.**
> L24: - **Claude Code**: plugin from this repo's marketplace (above).
> L29: - **Any MCP host**: `bunx @rohirik/openltm-core mcp-serve`

## 星数曲线

```mermaid
xychart-beta
    title "RohiRIK/OpenLtm 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-10", "2026-12-21"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-22 30 → 2026-12-21 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aa7960a5346d` · [字段定义](../../DATASET.md)*
