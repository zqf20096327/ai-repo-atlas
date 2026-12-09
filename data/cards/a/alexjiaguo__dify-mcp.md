# alexjiaguo/dify-mcp

⭐ 33 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/alexjiaguo/dify-mcp) · [官网](https://github.com/alexjiaguo/dify-mcp) · 个人维护

**面向 AI agent 的 Dify 工作流自动化 MCP 服务器与 CLI**

将 Dify 控制台 API 封装为 200 个工具、22 个命名空间的统一注册表，提供 CLI 与 MCP 服务器（stdio/Streamable HTTP）两种接入面，供任意支持 shell 或 MCP 的 agent 程序化创建、连线、校验、试运行与发布 Dify 工作流。采用 cookie+CSRF 会话认证并自动刷新（macOS 存 keychain），破坏性操作需显式 confirm，图结构离线校验，操作审计日志，支持 --dry-run。提供 PAT 管理、.ifpkg 便携包导入导出、知识库操作等能力；覆盖 Dify 1.16–1.20 版本并有明确兼容矩阵。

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

- 200 个工具覆盖 Dify 控制台 API（应用创建、图编排、草稿运行、发布、版本管理）
- CLI 与 MCP 服务器双接入面，兼容 24 个宿主 agent 及任意 shell 型 agent
- cookie+CSRF 会话自动刷新，PAT 创建/吊销，破坏性操作 confirm 门控与审计日志
- DSL 离线校验、--dry-run 差异预览、.ifpkg 包备份与跨实例迁移

## 适用场景

- 让 Claude Code 等 agent 自动搭建并测试 Dify 工作流
- 批量备份/迁移多个 Dify 实例间的应用
- 脚本化管理 Dify 知识库、成员与插件配置

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: **dify-mcp** is the bridge. It exposes the **entire Dify console API** as a unified
> L25: MCP server (stdio or Streamable HTTP) any MCP-compatible host can attach. Same 200 tools, same JSON
> L37: dify-mcp is agent-agnostic by design — no SDK lock-in, no proprietary protocol. If your

## 星数曲线

```mermaid
xychart-beta
    title "alexjiaguo/dify-mcp 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-18", "2026-11-25", "2026-11-28", "2026-12-09"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-11-10 29 → 2026-12-09 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `3de1c4e00187` · [字段定义](../../DATASET.md)*
