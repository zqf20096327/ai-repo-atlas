# schmitech/orbit

⭐ 375 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：私有 RAG、自然语言查数据、工具调用 agent**

ORBIT（Open Retrieval-Based Inference Toolkit）将 AI 网关、检索引擎与 agent 运行环境集于一个 Apache 2.0 项目：通过 YAML 配置的适配器接入文件、SQL/NoSQL、向量库与 API，以混合检索和重排序支持自然语言问答；对外暴露 OpenAI 兼容端点，支持本地或托管模型、provider 回退与自动模型选择；集成 MCP 工具、A2A 协调、SSO、角色权限、PII 检测、审计日志与配额。提供 Docker 多 flavor 镜像（内嵌 OrbitChat UI 与文档对话）、无 Docker 的本地安装及 CLI。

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

- OpenAI 兼容端点统一接入本地/托管模型，支持 provider 回退与自动模型选择
- YAML 适配器连接文件、SQL、NoSQL、向量库与 API，混合检索与重排序
- 内置管理面板：API 密钥、用户、审计日志、MCP 工具配置
- 支持气隙（air-gapped）环境下的本地模型部署

## 适用场景

- 在企业内网自托管统一入口，用自然语言查询数据库和文档
- 通过一个兼容端点给多个应用提供模型服务并控制密钥与配额
- 连接 MCP 工具构建可执行操作的 agent
- 在无外网的私有环境用本地模型部署 RAG 问答

## 场景标签

`RAG` `模型网关` `聊天机器人` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L9:  **Ask questions across your databases, documents, and APIs through one OpenAI-compatible endpoint.**
> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L245: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-18"]
    y-axis "stars" 364 --> 376
    line [365, 366, 367, 366, 368, 369, 371, 374, 375, 375]
```

2026-11-19 365 → 2026-12-18 375（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `250e60b9a10c` · [字段定义](../../DATASET.md)*
