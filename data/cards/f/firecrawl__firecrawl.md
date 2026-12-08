# firecrawl/firecrawl

⭐ 217,549 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/firecrawl/firecrawl) · [官网](https://firecrawl.dev) · 组织维护

**为 AI agent 提供网页抓取与数据接入的基础设施**

Firecrawl 提供 web 搜索、页面抓取、全站爬取、URL 发现、批量抓取、页面交互（Interact）与无需 URL 的 Agent 检索能力，输出干净的 Markdown 或结构化数据，另通过 Alexandria 让 agent 调用公司文件、法院记录、论文等数据提供方。提供三种使用方式：本地单二进制（Firecrawl Local）、自托管服务器（apps/api）与云服务（Cloud，含搜索与 Alexandria）。通过 Python/Node 等 SDK、CLI 与 MCP 服务器接入 Claude Code、Cursor 等 agent 工具。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 7,166 位贡献者
- 涨星:近 1 天 **+426**(自 20261016 起算)
- 安装:pypi 包 `firecrawl-py` 月下载 5,339,910
- 平台:— · 协议:MCP

## 能力要点

- 支持搜索、抓取、爬取、URL 映射、批量抓取与 AI 提示驱动的页面交互
- 提供 MCP 服务器与 CLI，一键接入 Claude Code、Cursor、Gemini CLI 等 agent 工具
- 提供 Python/Node/Go/Rust 等多语言 SDK，并支持本地 localhost API（端口 3002）
- Alexandria 数据提供方库：agent 直接从来源获取公司文件、法院记录、论文等

## 适用场景

- 为 RAG 或 agent 应用抓取并清洗网页为 Markdown
- 爬取整站文档并按页保存为本地文件
- 让 agent 通过 MCP 在本地或云端执行搜索与抓取任务
- 以结构化 JSON 从页面提取数据供后续处理

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L31: **Knowledge infrastructure to make your agents smarter.**
> L33: Firecrawl connects your agents to the web, and to Alexandria, our library of everything else. On the web, your agen
> L37: - **Firecrawl Local.** One binary on your own machine. Clean Markdown, an MCP server for your agent, and the Firecr

## 星数曲线

```mermaid
xychart-beta
    title "firecrawl/firecrawl 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 197950 --> 219330
    line [199731, 200469, 200907, 201255, 201545, 201766, 202016, 202346, 202624, 203079, 204076, 205149, 206045, 206897, 207936, 209970, 210879, 211628, 212218, 212897, 213875, 214932, 216036, 216839, 217199, 217549, 217549]
```

2026-11-08 199,731 → 2026-12-08 217,549（+17,818）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `fa6c5b7097b6` · [字段定义](../../DATASET.md)*
