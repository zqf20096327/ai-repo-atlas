# VictoriaMetrics/mcp-victoriatraces

⭐ 20 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/VictoriaMetrics/mcp-victoriatraces) · [官网](https://victoriametrics.com) · 组织维护

**VictoriaTraces 的 MCP 服务器：让 AI 客户端查询与分析链路追踪**

为 VictoriaTraces 实现的 Model Context Protocol (MCP) 服务器，提供对 VictoriaTraces 实例的只读 API 访问，覆盖服务与操作查询、链路数据检索与分析，并内嵌可离线搜索的文档。支持 stdio、SSE、Streamable HTTP 三种传输模式，可连接自建实例或 VictoriaMetrics Cloud 部署，通过环境变量配置认证、TLS、租户与工具开关。README 提供 go install、二进制下载、Docker、源码构建与 Helm 安装途径，并给出 Cursor、Claude Desktop 等多种客户端接入配置。响应质量依赖所用客户端与模型。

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

- 暴露 VictoriaTraces 几乎全部只读 API（服务/操作查询、链路检索分析）
- 内嵌最新文档，支持无在线访问的文档搜索
- 支持 stdio、SSE、Streamable HTTP 三种传输模式
- 支持 VictoriaMetrics Cloud 部署集成

## 适用场景

- 在 AI 客户端中直接查询和分析 VictoriaTraces 链路数据
- 借助内嵌文档进行观测与调试任务
- 与其他观测类 MCP 服务器组合使用

## 场景标签

 · 领域:可观测性/MCP 基础设施

## 证据(README 行号)

> L10: The implementation of Model Context Protocol (MCP) server for VictoriaTraces.
> L12: This provides access to your VictoriaTraces instance and seamless integration with VictoriaTraces APIs and document
> L17: This MCP server allows you to use almost all read-only APIs of VictoriaTraces:

## 星数曲线

```mermaid
xychart-beta
    title "VictoriaMetrics/mcp-victoriatraces 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-20"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-21 19 → 2026-12-20 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5055ea97648a` · [字段定义](../../DATASET.md)*
