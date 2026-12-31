# SFDW-Cloud/x-intel

⭐ 6 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/SFDW-Cloud/x-intel) · 个人维护 · 中文 README

**面向 AI 客户端的 X.com 情报采集与增长分析 MCP 引擎**

以 MCP（Stdio + Streamable HTTP）、CLI 与 REST OpenAPI 三种形式暴露 34 个工具与 4 个资源的 X.com 数据采集引擎：基于纯 HTTP GraphQL 协议与纯 Python txid 离线签名，免 API Key 免登录执行搜人、搜列表、抓推文与热榜；本地 SQLite FTS5 存储采集结果并支持全文检索；提供每小时曝光流速、增长进度看板与跨语种信息差对比等分析工具。基础功能免 Cookie 可用，搜索加速与个性化时间线需导入登录 Cookie。要求 Python 3.10+，通过 git clone 后 pip 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 34 个 MCP 工具与 4 个只读资源，双通道 Stdio + Streamable HTTP 传输
- 纯 Python 0.07ms txid 离线签名，免 API Key、免浏览器即可查询
- 内置 6 大可插拽数据源自动降级路由（GraphQL/官方 API/Playwright 等）
- 本地 SQLite FTS5 中英文混合知识库，可导出 Markdown 情报简报

## 适用场景

- 让 Cursor/Claude Code 等 AI 客户端直接检索和分析 X.com 内容
- 免登录搜索博主、公开列表与全球实时热榜
- 追踪账号每小时曝光流速与增长达标进度
- 建立本地推文知识库并定期生成情报简报

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L3: **X-Intel** 是专为 **AI Agent 与开发者** 打造的**无界面静默后台（Headless）X.com (Twitter) 信息搜索、情报采集与本地 SQLite FTS5 知识库总控引擎**。
> L5: 传统 X 数据获取往往面临官方 API 昂贵、浏览器爬虫弹窗占资源且易触发前端水合阻塞、第三方公共接口频繁 500/503 限流以及**静态关注名单导致严重信息茧房**等痛点。X-Intel (`v1.4.0`) 内置了基于 **X
> L19: - **全生态多 Agent 客户端兼容（17 款主流 AI 客户端 + 远程工作流）**：同时提供 **Stdio MCP**、**Streamable HTTP MCP (`/mcp`)**、**CLI (`--json`)*

## 星数曲线

```mermaid
xychart-beta
    title "SFDW-Cloud/x-intel 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-27 4 → 2026-12-31 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6ac31249f5ec` · [字段定义](../../DATASET.md)*
