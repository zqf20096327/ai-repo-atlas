# googleanalytics/google-analytics-mcp

⭐ 4,076 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/googleanalytics/google-analytics-mcp) · 组织维护

**让 Gemini/Claude 等 AI 助手查询 Google Analytics 数据的 MCP 服务器**

Google 官方提供的 MCP 服务器：通过 Google Analytics Admin API 与 Data API 向 LLM 暴露 12 个工具，覆盖账户/属性信息查询、核心报告与漏斗/转化报告、实时报告，以及可选的资源写入（自定义维度、关键事件等，需 --allow-write 标志与相应权限）。可本地 stdio 运行（pipx），也可作为多租户无状态 HTTP 服务部署，支持端用户 OAuth 2.0 与内置 MCP OAuth 2.1 授权服务器，提供 Dockerfile 与 Cloud Run 部署方式。需要 Python 3.10+ 与配置好的 Google Cloud 凭据。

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

- 通过 Admin API 与 Data API 提供 12 个 MCP 工具，覆盖报告、实时数据与账户/属性查询
- 支持本地 stdio 与多租户无状态 HTTP 两种运行模式
- 内置 MCP OAuth 2.1 授权服务器，支持端用户各自 Google 账号登录
- 提供 Dockerfile 与 Cloud Run 部署路径，全部服务端参数可经环境变量配置

## 适用场景

- 在 Gemini CLI / Code Assist 中用自然语言查询 GA 报告与实时数据
- 在 Claude Code 中接入 Google Analytics 账户信息查询
- 为多用户 Agent 应用部署带端用户 OAuth 的共享分析查询服务

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: This repo contains the source code for running a local or remote multi-tenant
> L21: The server uses the
> L25: to provide several
> L189: To host `analytics-mcp` as a shared multi-tenant HTTP service (where each end

## 星数曲线

```mermaid
xychart-beta
    title "googleanalytics/google-analytics-mcp 星数(近 22 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3938 --> 4088
    line [3950, 3958, 3968, 3972, 3977, 3984, 3987, 4000, 4006, 4016, 4023, 4030, 4036, 4042, 4049, 4055, 4056, 4059, 4069, 4073, 4076, 4076]
```

2026-12-10 3,950 → 2027-01-02 4,076（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `192dee5a5942` · [字段定义](../../DATASET.md)*
