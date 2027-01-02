# schmitech/orbit

⭐ 383 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：让企业经统一端点访问私有数据与 agent**

ORBIT 是一个自托管的 AI 网关，将检索引擎与 agent 运行能力合并于一个 OpenAI 兼容 API 之后。用户以自然语言查询文件、SQL/NoSQL 数据库、向量存储与 API（YAML 适配器配置，混合检索与重排序），并可通过 MCP 工具、A2A 协调 agent。管理面板内置监控、API key、用户与审计日志、预算与成本控制、SSO/角色访问/PII 检测等运营功能，数据可存 SQLite/PostgreSQL/MongoDB。Docker 多种 flavor 启动，本地模型 flavor 无需 API key。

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

- OpenAI 兼容统一端点，支持本地或托管模型与 provider fallback、自动模型选择
- YAML 适配器接入文件、SQL/NoSQL、向量存储与 API，含混合检索与重排序
- 内置管理面板：API key、用户、审计日志、预算告警、SSO/RBAC/PII 检测
- 支持 MCP 工具（含 OAuth 登录服务器）与 A2A agent 协调

## 适用场景

- 用自然语言查询公司数据库、文档和 API
- 在自有基础设施上自托管（含气隙环境的本地模型部署）
- 接入 MCP 工具构建执行任务的 agent
- 按用户/模型/API key 设置预算并监控支出

## 场景标签

`聊天机器人` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L262: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.
> L267: |**Your choice of models**|Use local or hosted models through one OpenAI-compatible API, with provider fallbacks. 

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 368 --> 384
    line [369, 371, 374, 375, 378, 380, 381, 383, 383]
```

2026-12-04 369 → 2027-01-02 383（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `394858027e31` · [字段定义](../../DATASET.md)*
