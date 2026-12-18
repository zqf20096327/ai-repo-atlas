# last9/last9-mcp-server

⭐ 64 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**把可观测性数据接入 AI 助手的 MCP 服务器**

Last9 MCP Server 通过 MCP 协议向 AI 客户端暴露 Last9 的可观测性数据与操作工具：日志、指标、追踪、异常、告警、仪表盘、部署等。提供托管 HTTP 端点（OAuth 认证）与自托管 STDIO 两种运行方式，支持按 toolsets 裁剪工具、只读模式、写操作白名单、破坏性操作确认提示等控制。附带 Agent Skills 插件包，供 Claude Code、Cursor、Codex、Amp 客户端装载调查/查询/告警编写类技能。使用前需管理员在 API Access 生成 refresh token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管 HTTP 端点与自托管 STDIO 双模式，覆盖 Claude Code/Cursor/Windsurf/VS Code 等客户端
- 按 toolsets 裁剪暴露的工具（logs/traces/metrics/alerts/dashboards 等）
- 只读模式与 --allow-write-tools 写工具白名单，破坏性 delete_* 工具有确认提示
- 工具阶段耗时埋点（last9.phase.*）支持基线/候选构建的延迟对比

## 适用场景

- 让 AI 编码助手直接读取生产环境的日志、指标与追踪信号来定位故障
- 在只读模式下让 AI 做调查与查询，保留告警确认等少数写操作
- 通过 /last9:investigate-latency-spike 等技能命令执行延迟排查

## 场景标签

 · 领域:可观测性/AI 工具基础设施

## 证据(README 行号)

> L9: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L88: ## Self-Hosted (STDIO)

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-10", "2026-12-18"]
    y-axis "stars" 61 --> 65
    line [63, 62, 63, 64]
```

2026-11-19 63 → 2026-12-18 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f53ac223d73a` · [字段定义](../../DATASET.md)*
