# itential/itential-mcp

⭐ 36 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/itential/itential-mcp) · 组织维护

**连接 LLM 与 Itential 平台的 MCP 服务器，管理网络自动化**

为 Itential Platform 提供 MCP 协议接入的服务器，使 AI 客户端能够调用 79 个网络自动化工具：设备配置与命令执行、工作流启动与作业监控、平台健康监测、资源生命周期管理等，覆盖 13 个标签类别。支持 stdio 与 HTTP 两种传输方式、basic auth/OAuth 2.0/JWT 认证，通过标签系统过滤工具集。需 Python 3.11+ 与可访问的 Itential Platform 实例；敏感操作可开启操作员确认机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 79 个自动化工具，按 13 个标签类别组织，支持 include/exclude 过滤
- 支持 stdio 与 Streamable HTTP 传输，可选 TLS 加密
- 支持 basic auth、OAuth 2.0、JWT 与基于角色的访问
- 可选操作员确认（elicitation）与 OpenTelemetry 追踪

## 适用场景

- 让 AI 客户端代为执行设备配置备份与批量命令
- 通过对话监控工作流作业状态与平台健康
- 为平台管理员/网络工程师/开发者分配不同工具集

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: A Model Context Protocol _(MCP)_ server that provides comprehensive tools for connecting LLMs to Itential Platform.
> L23: - **79 Automation Tools** (all enabled by default): Comprehensive toolkit across 13 tag categories for all network 

## 星数曲线

```mermaid
xychart-beta
    title "itential/itential-mcp 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-23 36 → 2026-12-22 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `165093cb647c` · [字段定义](../../DATASET.md)*
