# A3Boy/dsh-web-tools

⭐ 51 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/A3Boy/dsh-web-tools) · 个人维护 · 中文 README

**为 DeepSeek Harness/MCP 客户端提供多源网页搜索与抓取工具**

面向 DeepSeek Harness（DSH）与 MCP 客户端的多源网页搜索与页面读取插件：提供 web_search、web_fetch、web_read 三个模型工具，内置 10 个搜索源并支持自定义 REST JSON 端点，具备多 key 轮换、故障自动切换、单发/对冲/RRF 融合三种并发路由模式。web_read 用本地 BM25 在字符预算内返回相关段落与章节大纲，避免长页面占满上下文。支持本地 CDP 会话读取小红书与 X 的笔记、评论与回复树（README 警告账号风控风险）。既可作为 DSH 原生插件，也可作为独立 stdio MCP 服务器运行。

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

- 内置 10 个搜索源 + 7 种一键自定义预设（Zhipu/Bocha/Elasticsearch/SearXNG 等）
- 自动故障切换、多 key 轮换与单发/对冲/RRF 融合路由策略
- web_read 以本地 BM25 排序按字符预算返回段落与章节大纲，无额外 LLM 调用
- CDP 连接本地 Chrome/Edge 读取小红书笔记/评论与 X 推文/回复树

## 适用场景

- 为 DSH 或 Cursor/Claude Code 等 MCP 客户端接入多源网络搜索
- 自托管 SearXNG 或内部搜索网关作为 agent 的搜索后端
- 读取小红书笔记评论与 X 完整对话线程供 agent 分析
- 长文档页按需读取相关段落以节省上下文 token

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Reliable multi-provider web search and page reading for DeepSeek Harness (DSH) and MCP clients**
> L38: - **Works inside DSH or standalone via MCP**: Ships both as a native DSH Web plugin and as a standard stdio MCP ser
> L36: - **10 built-in providers + custom endpoints**: Built-in support for Exa, Tavily, Serper (Google), Brave, Firecrawl

## 星数曲线

```mermaid
xychart-beta
    title "A3Boy/dsh-web-tools 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 42 --> 52
    line [43, 44, 45, 46, 47, 49, 51, 51]
```

2026-11-20 43 → 2026-12-19 51（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9779a871fad6` · [字段定义](../../DATASET.md)*
