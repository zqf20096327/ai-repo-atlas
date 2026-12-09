# ClickHouse/loom

⭐ 294 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/ClickHouse/loom) · [官网](https://loom.clickhouse.com/docs) · 组织维护 · 中文 README

**为 AI agent 提供共享长期记忆、文档检索与代码索引的 MCP 服务器**

自托管的 MCP 服务器，为 coding agent 提供跨会话共享长期记忆：记忆指向代码文件与符号，agent 读取或编辑相关代码时自动浮现；附带文档检索（RAG，支持 PDF/docx/pptx）、仓库代码索引（定义/调用者/变更影响查询）与多 agent 共享上下文（任务收件箱、命名空间、角色令牌）。数据存储于 ClickHouse，可选 Postgres；提供 Docker 安装脚本、Helm chart 及 Python/TypeScript SDK，默认安装无需 API key 即可启动。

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

- 记忆与代码符号关联，重构后跟随并变更告警
- 带引文来源的文档检索（RAG），支持 PDF/docx/pptx
- 多用户模式：命名空间、角色令牌与访问控制
- Python/TypeScript SDK、MCP server 及 Claude Code/Codex 插件

## 适用场景

- 让多个 coding agent 在会话间共享决策与经验教训
- 为多用户团队部署带权限控制的 MCP 记忆服务
- agent 编辑代码时自动获取相关记忆上下文
- 为 runbook 与经验文档构建带来源的问答检索

## 场景标签

`Agent 记忆` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Loom is an open-source, self-hosted MCP server that gives your agents long-term, shared
> L31: Agents connect through MCP, HTTP, Python or TypeScript. Self-host with Docker or
> L52: - **A code index of your repositories** that coding agents query for definitions,

## 星数曲线

```mermaid
xychart-beta
    title "ClickHouse/loom 星数(近 25 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 0 --> 322
    line [5, 8, 16, 55, 103, 135, 149, 166, 167, 173, 179, 191, 197, 226, 240, 245, 248, 253, 259, 263, 268, 278, 284, 294, 294]
```

2026-11-11 5 → 2026-12-09 294（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0b2cb3129235` · [字段定义](../../DATASET.md)*
