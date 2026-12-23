# RohiRIK/OpenLtm

⭐ 32 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/RohiRIK/OpenLtm) · 个人维护

**为 Claude Code 等 AI 编码 agent 提供本地长期记忆的插件**

以插件/MCP 服务形式为 AI 编码 agent 提供跨会话记忆：agent 工具 learn 写入决策与约定到本地 SQLite 数据库，会话启动时注入项目上下文与记忆索引，Claude Code 中每次 prompt 附带最多 5 条相关记忆，recall 工具按查询检索。支持本地关键词搜索，可选启用本地嵌入服务实现语义搜索；无账户、无遥测，云端组件（嵌入、LLM janitor、S3/R2 同步）默认关闭。记忆随时间衰减并支持浏览器界面审阅。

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

- 记忆存于单个本地 SQLite 文件，无账户无遥测
- 多个 agent（Claude Code/OpenCode/Pi/OpenClaw/Hermes）共享同一记忆库
- 提供 MCP 服务模式，任何 MCP host 可接入
- 记忆自动衰减、文件关联标记与浏览器审阅界面

## 适用场景

- 让 Claude Code 在新会话中记住之前的项目决策与约定
- 多个编码 agent 共享同一份项目记忆
- 在 shell/cron/CI 中按查询检索已存记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Long-term memory for AI coding agents. Your memories live in one local SQLite database.**
> L24: - **Claude Code**: plugin from this repo's marketplace (above).
> L30: - **Any MCP host**: `bunx @rohirik/openltm-core mcp-serve`

## 星数曲线

```mermaid
xychart-beta
    title "RohiRIK/OpenLtm 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-10", "2026-12-23"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-24 30 → 2026-12-23 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a4ee401b6e43` · [字段定义](../../DATASET.md)*
