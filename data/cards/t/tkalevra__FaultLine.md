# tkalevra/FaultLine

⭐ 21 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/tkalevra/FaultLine) · 个人维护

**面向本地 AI 的经校验知识图谱记忆服务器，经 MCP 共享**

为本地 AI 提供持久化、经写入校验的记忆层：每条消息经事实抽取（GLiNER2）与校验门后存入类型化知识图谱，而非文本摘要；事实可纠正，旧值归档。以 MCP 服务器形式对外提供，同一记忆库可被 OpenWebUI、Claude Desktop 等 MCP 客户端共享。多租户下每用户独立 PostgreSQL schema 实现物理隔离。要求 Docker 与外部 LLM 后端（本体不托管模型），支持 /expand 从文档构建领域本体。AGPL v3，Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入前校验事实，拒绝幻觉内容入库；纠正时旧值归档
- MCP 服务器：同一记忆库可供多个 MCP 客户端共享
- 多租户按独立 PostgreSQL schema 隔离，AI 另有独立 cortex 记忆库
- /expand 从在线文档或训练知识构建领域本体

## 适用场景

- 让本地 AI 记住我的设备、IP、偏好等人际事实并在下次会话取回
- 跨多个 AI 客户端共享同一份私有记忆
- 纠正 AI 记错的事实并保留历史

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9:  MCP
> L21: FaultLine exposes an MCP server. That means the same memory store is available to OpenWebUI, Claude Desktop, or any
> L152: Every user gets a **physically separate PostgreSQL schema** (`faultline_<user_id>`) — the sole user-memory boundar

## 星数曲线

```mermaid
xychart-beta
    title "tkalevra/FaultLine 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-26 20 → 2026-12-25 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `86cfb0ce2652` · [字段定义](../../DATASET.md)*
