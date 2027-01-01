# Mr-dong/MindMesh

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Mr-dong/MindMesh) · 个人维护 · 中文 README

**为个人 AI 代理提供自托管本地长期记忆的 SQLite 存储层**

MindMesh 是面向个人 AI 代理的自托管长期记忆层，以本地 SQLite 数据库保存持久偏好、带过期时间的例外规则与任务检查点。提供 CLI、Agent Skill、Python SDK、HTTP API、function calling 与 MCP server 六种接入方式；支持按上下文预算检索相关记忆、动作回执防重复重试、经用户审批的记忆写入与按键擦除历史，另提供 Docker 部署的本地 HTTP 服务。可选 Ollama 语义检索需自行配置嵌入模型，默认仅用词法检索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种接入方式：CLI、Agent Skill、MCP、function calling、Python SDK、HTTP API
- 数据存于本地 SQLite，local-first 架构
- 动作回执机制记录事件 ID 与证据引用，恢复任务时可读回执防重复
- 可选本地 Ollama 混合词法+向量检索，默认路径无需模型

## 适用场景

- 让个人助理跨会话记住时间偏好等约束
- 长会话压缩或重启后恢复任务进度与检查点
- 在不同助理之间选择性迁移已批准的偏好记忆
- 定期审查低置信度或过时的记忆条目

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: MindMesh is a self-hosted long-term memory layer for personal AI agents. It gives LLM assistants persistent prefere
> L31: |MCP|Native tool discovery in MCP hosts|MCP setup|

## 星数曲线

```mermaid
xychart-beta
    title "Mr-dong/MindMesh 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a5596c6d664e` · [字段定义](../../DATASET.md)*
