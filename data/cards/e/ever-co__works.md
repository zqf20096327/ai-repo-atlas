# ever-co/works

⭐ 208 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/ever-co/works) · [官网](https://ever.works) · 组织维护

**开源 agentic 运行时：AI 代理自动调研、生成并部署整站业务**

Ever Works 是一个开源 agentic 运行时，用户给出一个想法后，AI 代理按多步生成管线自动完成调研、长文内容生成、代码生成并将站点部署到指定托管平台；代码与内容均以 Git 版本控制，支持按计划持续更新。平台以 Turborepo monorepo 形式提供 Web UI、REST API、CLI、Admin、MCP 服务器与文档站，插件系统可扩展 AI 提供商、搜索、部署等类别。SaaS 版本声明处于 pre-release/testing 模式，需谨慎使用；生产环境推荐 PostgreSQL、Redis 与 Kubernetes。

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

- 想法到站点的自动化：单条 prompt 触发调研、写作、编码、部署全流程
- 多 AI 提供商插件：OpenAI、Anthropic、Google、Groq、Mistral、Ollama，经 OpenRouter 等网关接入
- 代码与内容均存于 Git，每次变更为提交，另支持社区 PR 回流
- 提供 MCP 服务器，将平台暴露给 AI 代理与 IDE

## 适用场景

- 输入一个想法，自动生成并部署一个内容型网站
- 以计划任务方式让代理持续维护和更新已生成的站点
- 通过 CLI 或 Headless API 以程序化方式驱动生成流程

## 场景标签

`代码生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: [Ever® Works™][uri_everworks] - **The Workshop for AI** - an open-source, extensible, **agentic runtime** that auto
> L16: - ✍️ **AI content generation** — long-form, structured, ready-to-publish content
> L34: - **Multi-provider AI** — bring your own models and keys (OpenAI, Anthropic, Google, Groq, Mistral, Ollama, and mor

## 星数曲线

```mermaid
xychart-beta
    title "ever-co/works 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 204 --> 209
    line [205, 206, 207, 208]
```

2026-12-06 205 → 2026-12-12 208（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `e39c257ff311` · [字段定义](../../DATASET.md)*
