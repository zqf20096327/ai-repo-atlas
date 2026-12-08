# ratel-ai/ratel

⭐ 586 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ratel-ai/ratel) · [官网](https://www.ratel.sh/) · 组织维护

**自托管的 AI agent 追踪分析与改进平台**

Ratel 是自托管平台：agent 通过 OTLP/API 发送 traces、工具与技能目录，平台从流量中得出 agent 健康信号、工作流与自我修正、主题、意图聚类、工具探索与匹配质量等 readings。单个应用加一个 Postgres 即可运行，后台任务队列内建于应用；模型 key 可选，无 key 时不做出站模型调用，用户通过 MODEL_PROVIDER 等环境变量自选模型供应商。提供 TypeScript 与 Python SDK，agent 可经 MCP 查询 Ratel；部署方式覆盖安装脚本、云一键部署（AWS/Azure/GCP/DigitalOcean/Hetzner）与 docker compose。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管：一个应用加一个 Postgres，无需独立 worker/scheduler
- 模型 key 可选，无 key 时零出站模型调用，缺失 readings 自行标记 skipped
- MODEL_PROVIDER 支持自选供应商或自运行服务器（Ollama/llama.cpp/LiteLLM）
- agent 可经 MCP 查询 Ratel，提供 Claude Code/Cursor 等集成配置

## 适用场景

- 在自己基础设施上观测 agent 的行为与失败点
- 分析用户实际向 agent 请求的内容与工具匹配质量
- 部署后通过 MCP 让 agent 查询自身运行数据

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: Ratel is a self-hosted platform for AI agents. Your agent sends it traces and its catalog of tools and skills. Rate
> L21: - **Ingest and catalog APIs:** OTLP traces and logs, SDK events, catalog pull, skills and intent graph sync, authen
> L126: 3. To let an agent query Ratel, connect it over MCP: `POST <BASE_URL>/api/mcp` with `Authorization: Bearer <projec

## 星数曲线

```mermaid
xychart-beta
    title "ratel-ai/ratel 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 551 --> 589
    line [554, 555, 557, 559, 561, 562, 563, 564, 566, 567, 566, 568, 569, 572, 573, 576, 581, 582, 585, 586, 586]
```

2026-11-08 554 → 2026-12-08 586（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ea3350de39d2` · [字段定义](../../DATASET.md)*
