# fastcrw/crw

⭐ 1,365 · Rust · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/fastcrw/crw) · [官网](https://fastcrw.com) · 个人维护

**面向开发者与 AI agent 的 Rust 网页抓取/爬取/搜索 API**

fastCRW 是 Rust 编写的单二进制网页工具，提供 scrape、crawl、map、search、extract 五种操作，把 URL 转为 markdown、HTML、链接、截图或结构化 JSON，API 与 Firecrawl 的 /scrape、/crawl、/search 端点兼容。可通过 CLI、Python SDK、Node SDK、MCP server 四种方式使用，支持本地自托管与托管 API（含 key 配置）两种部署。README 未给出 Docker 安装方式。基准数据为项目自述。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Firecrawl 兼容 API（/scrape、/crawl、/search）
- scrape/crawl/map/search/extract 五种操作，输出 markdown/JSON/截图
- 提供 CLI、Python SDK、Node SDK 与 MCP server 四种接入方式
- 本地二进制自托管与托管 API 两种模式

## 适用场景

- 把网页转为 markdown/JSON 供 LLM 处理
- 为 AI agent 提供 MCP 抓取与搜索服务
- 自托管替代方案用于站点爬取与结构化提取

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6:  JSON with one engine for search, scrape, map, crawl, and extract.
> L44: Claude Code, Cursor, Codex, Gemini CLI, OpenCode and Windsurf are picked up

## 星数曲线

```mermaid
xychart-beta
    title "fastcrw/crw 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1225 --> 1371
    line [1237, 1241, 1244, 1250, 1253, 1255, 1260, 1263, 1272, 1277, 1282, 1286, 1290, 1296, 1313, 1316, 1321, 1327, 1336, 1338, 1342, 1345, 1346, 1353, 1359, 1359]
```

2026-11-08 1,237 → 2026-12-08 1,359（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ed5f3c0d86d4` · [字段定义](../../DATASET.md)*
