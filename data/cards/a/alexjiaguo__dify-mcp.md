# alexjiaguo/dify-mcp

⭐ 34 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/alexjiaguo/dify-mcp) · [官网](https://github.com/alexjiaguo/dify-mcp) · 个人维护

**让 AI Agent 通过 234 个工具编程化操作 Dify 工作流的 MCP 服务器与 CLI**

将 Dify 控制台与 OpenAPI 接口封装为统一工具注册表，提供 CLI 与 MCP 服务器（stdio 或本地 HTTP）两种调用面，共 234 个工具、24 个命名空间，覆盖应用创建、工作流图编辑校验、测试运行、发布、版本管理、A2A 外部 Agent、CSV 日志导出、PAT 认证、.ifpkg 便携包与备份迁移。破坏性操作需 confirm 确认，变更均记审计日志，支持 --dry-run。需要 Node >= 23.6。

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

- 234 个工具覆盖 Dify 控制台与 OpenAPI 全部操作面
- CLI + MCP 服务器双调用面，兼容任何可执行 shell 或支持 MCP 的 Agent
- Cookie + CSRF 会话自动捕获刷新，支持 PAT 认证
- 离线图校验、dry-run 差异、确认门与审计日志

## 适用场景

- 让 AI Agent 替我在 Dify 里创建、测试并发布工作流
- 批量备份、迁移多个 Dify 实例间的应用
- 导出工作流与会话日志为 CSV 做分析

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: **dify-mcp** is the bridge. It exposes the **entire Dify console & OpenAPI surface** as a unified
> L44: dify-mcp is agent-agnostic by design — no SDK lock-in, no proprietary protocol. If your

## 星数曲线

```mermaid
xychart-beta
    title "alexjiaguo/dify-mcp 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-12-16", "2026-12-22"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 34]
```

2026-11-23 31 → 2026-12-22 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `927cd6f1c1a7` · [字段定义](../../DATASET.md)*
