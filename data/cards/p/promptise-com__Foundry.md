# promptise-com/Foundry

⭐ 903 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/promptise-com/Foundry) · [官网](https://www.promptise.com/) · 组织维护

**构建与运行 AI agent 的 Python 框架，含运行时与治理**

Promptise 是一个用于构建 agentic 系统的 Python 框架，分为三层：Agent（逐步推理与自检）、Interface（通过 MCP 服务器/客户端安全访问工具与数据）、Harness（运行时，提供预算、健康、触发器、日志回放等无人值守运行能力）。通过 @tool 装饰器把 Python 函数注册为工具，支持从 OpenAPI/Swagger 生成 MCP 服务器（MCPcast）。框架内置多租户隔离、服务端人工审批、agent 身份认证（Entra ID/AWS/Google Cloud/OIDC）与防篡改审计链，安全组件可本地离线运行。通过 pip 安装，需要配置模型 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三层结构：Agent 推理、Interface 工具接入（MCP）、Harness 运行时
- @tool 装饰器将 Python 函数转为工具，MCP 服务器工具自动发现
- MCPcast 从 OpenAPI/Swagger 生成带测试与 Dockerfile 的 MCP 服务器项目
- 内置多租户隔离、服务端审批门、agent 身份与审计链

## 适用场景

- 为已有 API 快速生成供 agent 调用的 MCP 服务器
- 构建需要多租户隔离与人工审批的企业 agent 系统
- 以 cron/事件触发器无人值守运行 agent 并记录审计
- 在离线/本地环境中运行完整的 agent 技术栈

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: **The framework for agentic intelligence.**
> L20: Promptise gives you everything an agentic system needs, in one place and working together from the first line: agen
> L63: `promptise.toml` is to an agent project what `package.json` is to a Node project: it names the `main` file, the scr

## 星数曲线

```mermaid
xychart-beta
    title "promptise-com/Foundry 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 895 --> 904
    line [896, 897, 898, 899, 900, 901, 902, 903, 903]
```

2026-11-23 896 → 2026-12-22 903（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `f0382b4d7ca8` · [字段定义](../../DATASET.md)*
