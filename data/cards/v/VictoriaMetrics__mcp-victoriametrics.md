# VictoriaMetrics/mcp-victoriametrics

⭐ 253 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/VictoriaMetrics/mcp-victoriametrics) · [官网](https://victoriametrics.com/) · 组织维护

**连接 MCP 客户端与 VictoriaMetrics 实例的 MCP 服务器**

为 VictoriaMetrics 实现的 Model Context Protocol 服务器，向 MCP 客户端暴露 VictoriaMetrics 的只读 API 与嵌入式文档检索，覆盖指标查询与画图、指标/标签列举与导出、告警与记录规则分析、基数探索、查询解释与 relabel/降采样/保留策略调试等。支持 stdio、SSE、Streamable HTTP 三种运行模式，可通过环境变量连接自建实例或 VictoriaMetrics Cloud，提供二进制、Docker、源码构建与 Helm 安装途径，并附公开测试实例。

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

- 暴露 VictoriaMetrics 几乎全部只读 API（VMUI 可用功能）
- 内嵌可离线搜索的 VictoriaMetrics 文档
- 支持 stdio/SSE/Streamable HTTP 三种传输模式
- 支持 VictoriaMetrics Cloud API key 接入

## 适用场景

- 在 MCP 客户端中用自然语言查询和调试 VictoriaMetrics 指标
- 让 AI 助手分析告警与记录规则、解释查询语句
- 无网络环境下检索内嵌的 VictoriaMetrics 文档

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: The implementation of Model Context Protocol (MCP) server for VictoriaMetrics.
> L13: It can give you a comprehensive interface for monitoring, observability, and debugging tasks related to your Victor
> L163: - `stdio` - Standard input/output mode, where the server reads commands from standard input and writes responses t

## 星数曲线

```mermaid
xychart-beta
    title "VictoriaMetrics/mcp-victoriametrics 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-11-27", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-18"]
    y-axis "stars" 245 --> 253
    line [246, 247, 249, 248, 250, 251, 252, 252]
```

2026-11-19 246 → 2026-12-18 252（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8665d9397652` · [字段定义](../../DATASET.md)*
