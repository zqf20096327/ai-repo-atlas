# docdyhr/simplenote-mcp-server

⭐ 21 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/docdyhr/simplenote-mcp-server) · 个人维护

**让 Claude Desktop 读写管理 Simplenote 笔记的 MCP 服务器**

基于 MCP Python SDK 实现的 MCP 服务器，将 Simplenote 笔记接入 Claude Desktop 等 MCP 客户端，使模型可对笔记执行创建、更新、删除、全文搜索、标签管理、版本回滚、导出、重复合并等 20 余项工具操作。提供内存缓存与后台同步、环境变量令牌认证、可选 AES-256-GCM 客户端加密。支持 Docker、Docker Compose 与 Helm/Kubernetes 部署，非 Docker 需 Python 3.10+；非回环绑定 HTTP 时强制要求 Bearer token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 20+ 个 MCP 工具：笔记增删改查、布尔搜索、标签与版本管理、导出、合并重复
- 内存缓存与后台同步，支持分页与查询结果缓存
- 可选客户端 AES-256-GCM 加密（Simplenote 本身无静态加密）
- 支持 Docker 多阶段构建、Helm chart 与 Kubernetes 部署

## 适用场景

- 把 Simplenote 作为 Claude Desktop 的记忆后端
- 通过对话对笔记做搜索、整理与批量打标签
- 将服务器部署到 Kubernetes 供团队接入

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L11: A lightweight MCP server that integrates Simplenote with Claude Desktop using the MCP Python SDK.
> L55: - 🧩 **MCP Compatible**: Works with Claude Desktop and other MCP clients

## 星数曲线

```mermaid
xychart-beta
    title "docdyhr/simplenote-mcp-server 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-22", "2026-12-23"]
    y-axis "stars" 19 --> 23
    line [21, 20, 21, 22, 21, 21]
```

2026-11-24 21 → 2026-12-23 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f2e3b5ae5eae` · [字段定义](../../DATASET.md)*
