# ClickHouse/loom

⭐ 323 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/ClickHouse/loom) · [官网](https://loom.clickhouse.com/docs) · 组织维护 · 中文 README

**给编码 agent 提供团队共享长期记忆与代码索引的自托管服务器**

基于 ClickHouse 的自托管 MCP 服务器，为团队编码 agent 提供共享记忆、文档检索与代码索引。记忆条目链接到代码符号与文件，索引后提交会跟踪定义移动并标记 changed/moved/missing 状态；提供 Claude Code/Codex 插件、Cursor 经代码工具读取、Python/TypeScript SDK。支持 Docker 安装脚本与 Helm/Kubernetes 部署，多用户模式含命名空间与角色令牌；LLM/嵌入模型需在设置中另行配置。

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

- 记忆与代码符号链接，代码重构后链接跟随并标记状态
- MCP/HTTP/Python/TypeScript 多种接入方式
- 自托管于 ClickHouse，可选 Postgres 存活状态
- 文档检索含 PDF/docx/pptx 并带引用

## 适用场景

- 团队多个编码 agent 共享跨会话的经验教训
- 代码重构后自动标记过时的记忆条目
- 为 agent 应用提供按用户的记忆服务
- 检索带引用的项目文档与 runbook

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L51: Loom is an open-source (Apache-2.0), self-hosted MCP server. Agents
> L52: reach it over MCP, HTTP, Python or TypeScript, and memory and the code index are
> L53: stored in ClickHouse.

## 星数曲线

```mermaid
xychart-beta
    title "ClickHouse/loom 星数(近 24 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 117 --> 341
    line [135, 149, 166, 167, 173, 179, 191, 197, 226, 240, 245, 248, 253, 259, 263, 268, 278, 284, 294, 304, 309, 313, 318, 323]
```

2026-11-16 135 → 2026-12-15 323（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a1d3a52b9b36` · [字段定义](../../DATASET.md)*
