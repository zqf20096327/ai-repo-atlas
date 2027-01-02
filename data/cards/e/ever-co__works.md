# ever-co/works

⭐ 221 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ever-co/works) · [官网](https://ever.works) · 组织维护

**开源 agentic 运行时：AI 代理自主调研、生成并部署整站业务**

以 TypeScript monorepo 形式提供的 agentic 平台：输入一个想法后，代理执行调研、生成长文内容、生成完整代码仓库，并部署到用户选择的托管目标，代码与内容均以 Git 版本管理，支持定时持续更新。平台含 Web UI、REST API、CLI、Admin 与 MCP server 多端，通过插件系统接入 AI 提供商、搜索、截图、Git 与部署等能力，支持 OpenRouter 等网关自带模型与密钥。生产推荐 PostgreSQL、Redis 与 Kubernetes；SaaS 版本标注为 pre-release/testing 模式。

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

- Idea-to-site 流水线：调研→写作→代码生成→多目标部署
- 多端形态：Web UI、REST API、CLI、Admin、MCP server（monorepo）
- 插件系统覆盖 AI 提供商、搜索、内容抽取、Git、部署、流水线
- 代码与内容全部 Git 版本化，支持定时持续改进

## 适用场景

- 输入一个想法让代理自动完成调研、写作、建站并部署
- 用定时任务让生成站点持续更新内容
- 通过 MCP server 把平台暴露给 IDE 与其他 AI 代理
- 自托管并自带模型密钥运行内容生产流水线

## 场景标签

`代码生成` `Agent 框架` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L11: [Ever® Works™][uri_everworks] - **The Workshop for AI** - an open-source, extensible, **agentic runtime** that auto
> L34: - **Multi-provider AI** — bring your own models and keys (OpenAI, Anthropic, Google, Groq, Mistral, Ollama, and mor

## 星数曲线

```mermaid
xychart-beta
    title "ever-co/works 星数(近 13 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 204 --> 222
    line [205, 206, 207, 208, 209, 212, 213, 215, 218, 219, 220, 221, 221]
```

2026-12-06 205 → 2027-01-02 221（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `bb893f0951ca` · [字段定义](../../DATASET.md)*
