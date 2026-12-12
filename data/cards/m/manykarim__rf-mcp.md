# manykarim/rf-mcp

⭐ 121 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/manykarim/rf-mcp) · 个人维护

**让编码 Agent 通过 MCP 发现、编写、调试 Robot Framework 测试**

基于 RobotCode CLI 与 FastMCP 的 Model Context Protocol 服务器，面向 Claude Code、Codex、Copilot 等编码 Agent，提供 8 个工具覆盖测试的发现、语义分析、文档、执行、结果查询、REPL 编写与断点调试，并按库给出错误恢复提示。支持本地、远程测试容器与零守护进程三种拓扑，通过 SKILL.md 分层提供技能，内置 OpenTelemetry 指标。2.0 版基于 RobotCode CLI 重写，尚未发布到 PyPI。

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

- 8 个基于 robotcode 的 MCP 工具（发现/分析/文档/执行/结果/REPL/调试/诊断）
- 3 种执行拓扑：本地、远程测试容器、零守护进程远程 MCP
- SKILL.md 技能分层服务（项目本地/插件目录/内置），支持热加载
- 内置 OpenTelemetry 子 span 与指标

## 适用场景

- 在 Claude Code 等 Agent 中直接编写和调试 Robot Framework 测试
- 通过远程测试容器在带浏览器的环境执行测试
- 为团队定制项目专属技能与错误恢复提示

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: `rf-mcp` is a lean, customizable Model Context Protocol (MCP) server built on **RobotCode (`>=2.9.0.dev115`) CLI**,
> L25: It empowers coding agents (**Claude Code**, **OpenAI Codex**, **Google Antigravity (`agy`)**, **GitHub Copilot**, *

## 星数曲线

```mermaid
xychart-beta
    title "manykarim/rf-mcp 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 117 --> 122
    line [118, 119, 120, 121, 121]
```

2026-11-13 118 → 2026-12-12 121（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a2437c961125` · [字段定义](../../DATASET.md)*
