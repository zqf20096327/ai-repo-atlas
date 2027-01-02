# lycorp-jp/awx-mcp

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lycorp-jp/awx-mcp) · 组织维护

**连接 AI 助手与 AWX 自动化平台的 MCP 服务器**

通过 AWX REST API v2 将 MCP 客户端接入 AWX：检查失败作业、读取执行日志、管理自动化资源，权限沿用调用者的 AWX token/RBAC。覆盖 20 个领域的 145 个工具（默认启用 141，4 个凭据写入工具需显式 opt-in），支持本地 stdio、`--serve` 中央 HTTP 服务器（逐调用者 token 透传）与 `--remote` 代理三种部署模式，提供只读模式、工具集筛选、TLS、JSONL 用量日志。目前仅支持从 GitHub 安装，PyPI/GHCR 发布尚待首次 release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 145 个 MCP 工具覆盖 20 个 AWX 领域（清单、作业、工作流、RBAC 等）
- 只读模式 `AWX_MCP_READ_ONLY` 启动时仅暴露读工具
- 支持本地 stdio 与多用户中央 HTTP 服务器（per-user token 透传）
- TLS、token 缓存与可轮转的 JSONL 用量/访问日志

## 适用场景

- 让 AI 助手查看和排查 AWX 中失败的自动化作业
- 在 MCP 客户端中读取作业执行日志与系统状态
- 团队共享一个多用户中央 MCP 服务器管理 AWX 自动化

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Connect your MCP client to AWX to inspect failed jobs, read execution logs, and manage automation with the caller’s 
> L59: > The LLM analyzes the user's request, selects the appropriate MCP tool, and the AWX MCP server calls the AWX REST 
> L77: |145 tools across 20 AWX domains|Inspect inventories, jobs, workflows, projects, RBAC, and system state from one MC

## 星数曲线

```mermaid
xychart-beta
    title "lycorp-jp/awx-mcp 星数(近 3 点)"
    x-axis ["2026-12-12", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-12 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `c4f7804ccde8` · [字段定义](../../DATASET.md)*
