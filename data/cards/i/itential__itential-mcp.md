# itential/itential-mcp

⭐ 36 · Python · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/itential/itential-mcp) · 组织维护

**面向平台工程师的 MCP 服务器：让 LLM 操作 Itential 网络自动化平台**

将 Itential Platform 接入 MCP 协议的服务器：提供 79 个默认启用的自动化工具，覆盖设备配置、命令执行、合规管理、工作流执行、作业跟踪、平台健康监控、适配器与应用生命周期管理等 13 个标签类别。支持 stdio 与 HTTP 两种传输方式、basic auth/OAuth 2.0/JWT 认证、基于标签的工具过滤，以及 CLI/环境变量/配置文件三种配置途径。需 Python 3.11+ 且可访问 Itential Platform 实例；操作确认（elicitation）与 OpenTelemetry 追踪默认关闭、需显式开启。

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

- 79 个自动化工具，按 13 个标签类别组织并支持标签过滤
- stdio 与 Streamable HTTP 传输，可选 TLS 加密
- 支持 basic auth、OAuth 2.0、JWT 与基于角色的访问
- 可选的 MCP elicitation 操作确认与 OpenTelemetry 追踪

## 适用场景

- 让 AI 助手代为管理网络设备配置与合规计划
- 通过自然语言启动和监控自动化工作流
- 运维人员查询平台健康状态并管理应用/适配器生命周期

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: A Model Context Protocol _(MCP)_ server that provides comprehensive tools for connecting LLMs to Itential Platform.
> L23: - **79 Automation Tools** (all enabled by default): Comprehensive toolkit across 13 tag categories for all network 

## 星数曲线

```mermaid
xychart-beta
    title "itential/itential-mcp 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-10 36 → 2026-12-09 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `154f67db8b04` · [字段定义](../../DATASET.md)*
