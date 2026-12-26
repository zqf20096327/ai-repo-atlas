# schmitech/orbit

⭐ 381 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：统一端点访问数据库、文档与 API 的 RAG 与 Agent**

ORBIT 是一个自托管的 AI 网关，将检索、Agent 与自然语言数据访问整合到一个 OpenAI 兼容端点之后。核心机制：YAML 配置的适配器接入文件、SQL、NoSQL、向量库与 API，做混合检索与重排；支持本地或托管模型、provider 回退与自动模型选择；内置 MCP 工具调用、A2A 协调、SSO、角色权限、PII 检测、审计日志与配额管理，数据存于 SQLite/PostgreSQL/MongoDB。Docker 镜像开箱即用，含管理后台与 OrbitChat Web UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点统一访问本地/托管模型，支持 provider 回退
- YAML 适配器接入 SQL/NoSQL/文件/向量库/API，混合检索与重排
- MCP 工具调用、OAuth 登录服务器接入、A2A 与异步消息协调
- 内置管理后台：API key、用户、审计日志、监控，无付费分层

## 适用场景

- 在私有基础设施上用自然语言查询数据库和文档
- 为内网/离线环境部署本地模型的 AI 服务
- 通过一个端点为多个应用提供带权限与审计的 LLM API

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L217: - **Providers:** Enable a provider in `config/inference.yaml`, set its credential in `.env`, and select it globall

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 365 --> 382
    line [367, 366, 368, 369, 371, 374, 375, 378, 380, 381, 381]
```

2026-11-27 367 → 2026-12-26 381（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e3da3a27249f` · [字段定义](../../DATASET.md)*
