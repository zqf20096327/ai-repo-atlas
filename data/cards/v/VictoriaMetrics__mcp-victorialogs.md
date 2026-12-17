# VictoriaMetrics/mcp-victorialogs

⭐ 116 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/VictoriaMetrics/mcp-victorialogs) · [官网](https://victoriametrics.com/) · 组织维护

**为 VictoriaLogs 提供 MCP 协议接入的服务器**

VictoriaLogs 的 Model Context Protocol 服务器实现，向 MCP 客户端暴露 VictoriaLogs 的只读 API，覆盖日志查询、实例参数查看、流/字段列举、统计查询等 Web UI 中的功能，并内嵌可离线检索的 VictoriaLogs 文档。支持 stdio、SSE、Streamable HTTP 三种传输模式，可对接 VictoriaMetrics Cloud 部署，提供 Prometheus 格式指标与健康检查端点。由 VictoriaMetrics 团队维护，README 提示响应质量取决于所用客户端与模型。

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

- 暴露 VictoriaLogs 几乎全部只读 API（查询日志、流/字段列举、统计指标）
- 内嵌最新文档，支持无联网的文档搜索
- 支持 stdio/SSE/Streamable HTTP 三种模式及 Docker、Helm 部署
- 可对接 VictoriaMetrics Cloud 的 VictoriaLogs 部署

## 适用场景

- 在 Cursor 或 Claude Desktop 中用自然语言查询和分析 VictoriaLogs 日志
- 结合日志工具与文档搜索排查 VictoriaLogs 实例问题
- 将日志观测能力集成到 MCP 客户端自动化流程中

## 场景标签

 · 领域:可观测性/日志基础设施

## 证据(README 行号)

> L9: The implementation of Model Context Protocol (MCP) server for VictoriaLogs.
> L11: This provides access to your VictoriaLogs instance and seamless integration with VictoriaLogs APIs and documentatio
> L16: This MCP server allows you to use almost all read-only APIs of VictoriaLogs, i.e. all functions available in Web UI

## 星数曲线

```mermaid
xychart-beta
    title "VictoriaMetrics/mcp-victorialogs 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-17"]
    y-axis "stars" 110 --> 117
    line [111, 112, 114, 115, 116, 116]
```

2026-11-18 111 → 2026-12-17 116（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `aa4125a6f420` · [字段定义](../../DATASET.md)*
