# apache/skywalking-mcp

⭐ 43 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/apache/skywalking-mcp) · [官网](https://skywalking.apache.org/) · 组织维护

**让 AI agent 查询 SkyWalking APM 数据的 MCP 服务器**

Apache SkyWalking 生态下的 MCP 服务器，用 Go 编写，将 SkyWalking OAP 的可观测性数据暴露给 AI agent。提供 stdio、sse、streamable 三种传输方式，含 16 个工具（链路、日志、MQE 指标、元数据、事件、告警、拓扑查询）和 9 个引导分析用 prompt。安全机制包括浏览器 Origin 白名单校验与 DNS rebinding 防护。支持从源码构建或 Docker 镜像运行，可配置进 Cursor、Copilot、Claude Code 等 MCP 客户端。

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

- 16 个查询工具覆盖链路、日志、指标(MQE)、告警、拓扑、事件
- 支持 stdio/sse/streamable 三种传输协议
- 浏览器 Origin 白名单与 DNS rebinding 防护
- 提供性能分析、链路排查等 9 个引导式 prompt

## 适用场景

- 在 AI 编码助手中对话式查询微服务链路与告警
- 让 agent 通过 MQE 表达式计算和分析服务指标
- 通过自然语言排查错误链路与日志模式

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **SkyWalking-MCP**: A [Model Context Protocol][mcp] (MCP) server for integrating AI agents with Skywalking OAP and t
> L128: SkyWalking MCP provides the following tools to query and analyze SkyWalking OAP data:

## 星数曲线

```mermaid
xychart-beta
    title "apache/skywalking-mcp 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-12-03", "2026-12-07"]
    y-axis "stars" 38 --> 44
    line [39, 41, 42, 43, 43]
```

2026-11-07 39 → 2026-12-07 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cb194909ce92` · [字段定义](../../DATASET.md)*
