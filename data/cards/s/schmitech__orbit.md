# schmitech/orbit

⭐ 378 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：统一端点访问私有数据与模型**

ORBIT（Open Retrieval-Based Inference Toolkit）是自托管 AI 网关，将检索、代理与自然语言数据访问整合于一个 OpenAI 兼容端点。通过 YAML 配置的适配器连接文件、SQL、NoSQL、向量库与 API，支持混合检索与重排序；通过 MCP 工具调用与 A2A 协调代理。内置管理面板提供监控、API key、用户、审计日志等，无付费层级。数据可存于 SQLite/PostgreSQL/MongoDB，支持本地或云端模型，可离线部署。提供 Docker 镜像、源码安装及 CLI/浏览器客户端。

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

- OpenAI 兼容端点统一访问本地或托管模型，支持提供商回退与自动模型选择
- YAML 适配器连接文件、SQL、NoSQL、向量库与 API，含混合检索与重排序
- MCP 工具调用、技能路由与 A2A 代理协调
- 管理面板集成 SSO、角色权限、PII 检测、配额、审计日志，无付费层级

## 适用场景

- 私有数据场景下用自然语言查询数据库、文档与 API
- 在自有基础设施（含离线环境）部署企业级 AI 服务
- 将多个 MCP 工具接入代理并按技能路由请求
- 通过结构化决策输出做请求路由、工单分诊与内容审核

## 场景标签

`AI 助手` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L245: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.
> L250: |**Your choice of models**|Use local or hosted models through one OpenAI-compatible API, with provider fallbacks. 

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19"]
    y-axis "stars" 364 --> 379
    line [365, 366, 367, 366, 368, 369, 371, 374, 375, 378]
```

2026-11-20 365 → 2026-12-19 378（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8be7e3d468eb` · [字段定义](../../DATASET.md)*
