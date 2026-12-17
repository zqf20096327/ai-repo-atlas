# ever-co/works

⭐ 212 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/ever-co/works) · [官网](https://ever.works) · 组织维护

**开源 agentic 运行时：从想法自动研究、生成并部署整站业务**

Ever Works 是一个开源 agentic 运行时（AGPL-3.0），输入一个想法后由 AI agent 完成自主调研、长文内容生成、整站代码生成并多目标部署，代码与内容均以 Git 版本化。机制上采用可配置的多步生成 pipeline、插件系统（AI 提供商、搜索、部署、pipeline 等 10 类）、LangChain 统一模型接入、OpenRouter 默认网关，支持定时更新、Headless REST API、CLI 与 MCP server。限制：SaaS 处于 pre-release 测试模式；生产推荐 PostgreSQL/Redis/Kubernetes。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Idea-to-site 自动化：单条 prompt 生成研究、内容、代码并部署
- 多提供商 AI：OpenAI/Anthropic/Google/Groq/Mistral/Ollama，经 OpenRouter 等网关
- 10 类插件系统（AI、搜索、部署、pipeline 等），独立 ESM 包
- Web UI/API/CLI/Admin/MCP 多表面，Turborepo monorepo

## 适用场景

- 输入一个想法自动生成并上线内容型网站/目录站
- 自托管平台由 AI agent 定时维护与更新站点内容
- 通过 MCP 把平台暴露给 IDE 或其他 AI agent 使用
- 经 Headless API 程序化驱动内容与代码生成

## 场景标签

`Agent 框架` `代码生成` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L11: [Ever® Works™][uri_everworks] - **The Workshop for AI** - an open-source, extensible, **agentic runtime** that auto
> L30: - **Idea-to-site automation** — turn a single prompt into a researched, written, coded, and deployed result
> L34: - **Multi-provider AI** — bring your own models and keys (OpenAI, Anthropic, Google, Groq, Mistral, Ollama, and mor

## 星数曲线

```mermaid
xychart-beta
    title "ever-co/works 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 204 --> 213
    line [205, 206, 207, 208, 209, 212, 212]
```

2026-12-06 205 → 2026-12-17 212（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `589f9ae99379` · [字段定义](../../DATASET.md)*
