# langchain-ai/langsmith-cli

⭐ 81 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/langchain-ai/langsmith-cli) · 组织维护

**面向编码 Agent 的 LangSmith 资源查询管理 CLI**

LangSmith 官方 CLI，以 Agent 优先设计，提供对 projects、traces、runs、datasets、evaluators、experiments、threads 等资源的可脚本化查询与管理。关键机制包括：`langsmith setup` 为编码 Agent 安装技能与 MCP 服务器；gateway wrap 通过本地代理将 Anthropic/OpenAI 请求路由到 LangSmith LLM Gateway；输出支持 JSON/--jq 过滤与结构化退出码以供脚本与 Agent 判断可重试失败；多 profile 凭据管理支持 OS keychain 存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- langsmith setup 为 Claude Code/Cursor/Codex 等编码 Agent 配置技能与 MCP 服务器
- gateway wrap 本地代理转发 Anthropic/OpenAI 请求并自动刷新 OAuth 令牌
- 全部命令支持 --json/--jq 输出过滤，管道输出默认 JSON（1.0.0 起）
- 结构化退出码区分认证/限流/服务器错误等失败类型

## 适用场景

- 让编码 Agent 直接查询和分析应用的 traces 与实验结果
- 脚本化批量管理 LangSmith 项目、数据集与评估器
- 通过 gateway 统一给本地 Agent 工具注入模型凭据
- 自托管部署生成恢复管理员密码哈希

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agent-first CLI for querying and managing LangSmith resources.
> L5: Built for AI coding agents (deepagents, Claude Code, Cursor, etc.) and developers who need fast, scriptable access t
> L193: docs/agent-reference.md is a task-oriented reference for coding agents (Claude Code, Codex, Cursor and others): wh

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-cli 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-10", "2026-12-04"]
    y-axis "stars" 79 --> 82
    line [80, 81, 81]
```

2026-11-01 80 → 2026-12-04 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `62fc924a37bc` · [字段定义](../../DATASET.md)*
