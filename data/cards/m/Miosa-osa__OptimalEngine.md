# Miosa-osa/OptimalEngine

⭐ 66 · Elixir · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Miosa-osa/OptimalEngine) · 组织维护

**面向应用与 AI agent 的治理型数据层：统一记录、权限与溯源**

MIOSA 背后的数据与知识层：以类型化集合存储应用记录，以 sources/claims/知识图谱保存决策证据，支持全文、向量与图检索，并按 tenant/organization/workspace/collection 校验每个调用方的权限。提供 HTTP API、MCP server、TypeScript/Python SDK 与 CLI，支持 MIOSA Cloud 托管、桌面版与自托管（源码、容器、服务器）。默认 SQLite 存储，PostgreSQL 为可选后端；需 Elixir 1.17+ 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- tenant/organization/workspace 多层租户隔离，按键校验读改权限
- 记录每次写入的身份，凭记录版本拒绝过期编辑
- sources/claims/引用机制：早期决策仍可打开其引用的历史版本
- HTTP 与 MCP 供 agent 检索上下文，并回写工作结果

## 适用场景

- 作为多端应用的统一数据库并按调用方区分权限
- 为 AI agent 组装带权限约束的检索上下文
- 保存团队决策的证据链并追踪事实变更
- 跨组织隔离的多租户数据服务

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L13: It gives people, apps and AI agents a shared brain across organizations, workspaces and projects.
> L45: - **Context for AI agents.** Combine text, vector and graph retrieval to assemble relevant sources under the caller
> L63: **Self-hosted.** Run the open-source Engine on your laptop, your own servers or your cloud.

## 星数曲线

```mermaid
xychart-beta
    title "Miosa-osa/OptimalEngine 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 61 --> 67
    line [62, 65, 66, 66]
```

2026-12-28 62 → 2027-01-02 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8bf4fd213caf` · [字段定义](../../DATASET.md)*
