# manykarim/rf-mcp

⭐ 121 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/manykarim/rf-mcp) · 个人维护

**面向编码 Agent 的 Robot Framework 测试 MCP 服务器**

基于 RobotCode CLI 与 FastMCP 构建的 MCP 服务器，向接入的编码 Agent 提供 8 个工具：项目/测试发现、语义静态分析、关键字文档、测试执行、结果查询与合并、有状态 REPL 编写、实时调试与错误恢复提示。支持三种执行拓扑（本地、远程测试容器、零守护远程 MCP），并分层提供 SKILL.md 技能、自定义 hints.toml 与 OpenTelemetry 观测。安装方式包括 uv tool/pip/GitHub 安装与 Docker 镜像，通过 rf-mcp init 注册到各 Agent。限制：需 Python 3.11+ 与 uv，依赖 robotcode 预发布版。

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

- 8 个基于 robotcode 的 MCP 工具，覆盖发现/分析/文档/执行/结果/REPL/调试/诊断
- 三种执行拓扑：本地 stdio/http、远程测试容器、零守护远程 MCP + 本地 robotcode
- 分层 SKILL.md 技能服务，支持项目自定义技能与热加载
- OpenTelemetry 内置子 span 与指标

## 适用场景

- 让 Claude Code 等 Agent 自动编写、调试并执行 Robot Framework 测试
- 在远程测试容器上执行带浏览器的 UI 测试并回传结果
- 为团队项目注入自定义关键字库与页面对象的技能说明

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: `rf-mcp` is a lean, customizable Model Context Protocol (MCP) server built on **RobotCode (`>=2.9.0.dev230`) CLI**,
> L25: It empowers coding agents (**Claude Code**, **OpenAI Codex**, **Google Antigravity (`agy`)**, **GitHub Copilot**, *

## 星数曲线

```mermaid
xychart-beta
    title "manykarim/rf-mcp 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-26"]
    y-axis "stars" 117 --> 122
    line [118, 119, 120, 121, 121]
```

2026-11-27 118 → 2026-12-26 121（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5736082b352f` · [字段定义](../../DATASET.md)*
