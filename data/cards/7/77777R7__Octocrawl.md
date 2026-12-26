# 77777R7/Octocrawl

⭐ 10 · TypeScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/77777R7/Octocrawl) · [官网](https://octocrawl.dev) · 个人维护

**给 AI agent 与 RAG 用的网页抓取 MCP 服务与 API**

开源网页抓取与爬取工具包：把任意公开 URL 转为干净 Markdown，另输出 HTML、链接、图片 URL 与元数据，支持站点地图发现、整站爬取、URL 批量处理、JSON Schema 结构化抽取、JS 渲染与浏览器动作、PDF 文本层读取、定时监控。托管 MCP 无需 API key 即可试用（每天 20 页），注册账户获得爬取与批量配额；也可 npx 本地运行或 Docker Compose 自托管。每页附带 Evidence Record 记录 URL、抓取时间、状态与抽取证据，失败结果标注原因；服务端为 AGPL-3.0，客户端库为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个页面结果附带 Evidence Record（URL、抓取时间、状态、抽取证据）
- 结构化字段默认不调用模型直接从页面读取，模型回退为可选
- 失败结果带明确原因（如 cloudflare_challenge），拦截误判成功
- 托管 MCP 无 key 试用、npx 本地运行、Docker Compose 自托管三种方式

## 适用场景

- 为知识库收集文档页面转成 Markdown
- 让 Claude Code/Cursor 等 agent 通过 MCP 抓取网页数据
- 把网页表格与列表抽取为 JSON/CSV 用于分析
- 科研中引用网页数据并保留来源证据

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L23: **Web scraping MCP server and API: any public URL to clean Markdown. No API key needed to start.**
> L46: - **Web data inside your agent.** Connect Claude Code, Cursor, OpenCode or Codex through MCP, or build with REST, T

## 星数曲线

```mermaid
xychart-beta
    title "77777R7/Octocrawl 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e0fec84e16cd` · [字段定义](../../DATASET.md)*
