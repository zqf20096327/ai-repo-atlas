# VictoriaMetrics/mcp-victorialogs

⭐ 120 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/VictoriaMetrics/mcp-victorialogs) · [官网](https://victoriametrics.com/) · 组织维护

**面向 MCP 客户端的 VictoriaLogs 日志查询服务器**

VictoriaLogs 的 Model Context Protocol 服务器实现，让 MCP 客户端访问 VictoriaLogs 实例的只读 API，包括日志查询、流/字段列举、统计查询与实例参数查看，并内置离线可搜索文档。支持 stdio、SSE、Streamable HTTP 三种传输模式，可通过环境变量接入 VictoriaLogs 实例或 VictoriaMetrics Cloud 部署，提供 Docker、二进制、源码与 Helm 多种部署方式，并给出 Cursor、Claude Desktop、Claude Code 客户端配置示例。README 说明响应质量取决于所用客户端与模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 暴露 VictoriaLogs 几乎全部只读 API（日志查询、字段列举、统计指标）
- 内置离线文档搜索，无需在线访问
- 支持 stdio/SSE/Streamable HTTP 三种传输模式与 VictoriaMetrics Cloud 集成
- 提供 Docker、二进制、go install、源码构建与 Helm 多种安装方式

## 适用场景

- 在 Cursor/Claude Desktop 等客户端中用自然语言查询与调试 VictoriaLogs 日志
- 将 VictoriaLogs 日志能力接入自动化运维与可观测性工作流
- 无外网环境下搜索内置的 VictoriaLogs 文档

## 场景标签

 · 领域:可观测性/日志基础设施

## 证据(README 行号)

> L9: The implementation of Model Context Protocol (MCP) server for VictoriaLogs.
> L16: This MCP server allows you to use almost all read-only APIs of VictoriaLogs, i.e. all functions available in Web UI
> L143: |`MCP_SERVER_MODE`|Server operation mode. See Modes for details.|No|`stdio`|`stdio`, `sse`, `http`|

## 星数曲线

```mermaid
xychart-beta
    title "VictoriaMetrics/mcp-victorialogs 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 111 --> 121
    line [112, 114, 115, 116, 117, 118, 119, 120, 120]
```

2026-12-04 112 → 2027-01-02 120（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `51aba21cb04b` · [字段定义](../../DATASET.md)*
