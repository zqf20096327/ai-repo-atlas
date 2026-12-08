# ever-co/works

⭐ 206 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/ever-co/works) · [官网](https://ever.works) · 组织维护

**给企业主/开发者的全自动 AI 建站与内容运营平台**

开源的 agentic runtime：接收一个想法后，由自主 agent 完成调研、长文内容生成、整站代码生成并部署到用户指定主机，代码与内容均以 Git 版本管理，可按计划持续更新。支持插件系统扩展 AI 提供商、搜索、截图、Git、部署等环节，内置内容管理、Headless REST API、CLI、MCP server 与订阅计费。单仓库包含 Web UI、API、CLI、Admin、MCP、Docs 六个应用；生产环境推荐 PostgreSQL、Redis 与 Kubernetes。AGPL-3.0 许可，另有托管 SaaS（预发布测试阶段）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单提示词到已部署站点的 15 步标准生成流水线，含 Agent pipeline/Claude Code 等多种管线
- 代码与内容同存 Git，每次变更均为提交，可移植
- 多提供商 AI 接入：OpenAI、Anthropic、Google、Groq、Mistral、Ollama，经 OpenRouter 等网关
- 对外暴露 MCP server、Headless API 与 CLI 供程序化调用

## 适用场景

- 输入一个想法，让 agent 自动调研、写内容、建站并部署
- 让生成的目录站按计划每日自动更新
- 通过 MCP 把平台能力接入 IDE 或其他 AI agent
- 自托管整套内容生产与代码生成流水线

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: [Ever® Works™][uri_everworks] - **The Workshop for AI** - an open-source, extensible, **agentic runtime** that auto
> L34: - **Multi-provider AI** — bring your own models and keys (OpenAI, Anthropic, Google, Groq, Mistral, Ollama, and mor
> L86: - **<https://app.ever.works>** — SaaS (Important: it's currently in pre-release/testing mode, please use it cautiou

## 星数曲线

```mermaid
xychart-beta
    title "ever-co/works 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 204 --> 207
    line [205, 206, 206]
```

2026-12-06 205 → 2026-12-08 206（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `bd02b6108400` · [字段定义](../../DATASET.md)*
