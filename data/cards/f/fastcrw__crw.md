# fastcrw/crw

⭐ 1,409 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/fastcrw/crw) · [官网](https://fastcrw.com) · 组织维护

**给 AI Agent 用的 Firecrawl 兼容网页抓取/爬取/搜索 API**

Rust 实现的网页抓取工具，单一引擎提供 scrape、crawl、map、search、extract 五种操作，输出 markdown、HTML、链接、截图或 schema JSON，提供 Firecrawl 兼容的 /scrape、/crawl、/search API。可本地运行单个 Rust 二进制文件或使用托管云 API；附 CLI、Python/Node SDK 及 MCP server，安装时自动注册到已配置的 AI 编码工具。README 以基准数据宣称速度与内存占用表现，未给出具体硬件要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Firecrawl 兼容 API（/scrape、/crawl、/search），支持自托管
- scrape/crawl/map/search/extract 五种操作，输出 markdown 与结构化 JSON
- 提供 MCP server 与 CRW skill，安装时自动接入已配置的 AI 编码工具
- 提供 CLI、Python SDK（pip install crw）与 Node SDK（crw-sdk）

## 适用场景

- 让 AI Agent 通过 MCP 抓取网页并转成 markdown 供 LLM 读取
- 自托管爬虫服务，批量抓取站点页面并生成结构化字段
- 用 Firecrawl 兼容 API 替换现有抓取接入点

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L61: |**Scrape**|One URL to markdown, HTML, links, screenshots, or schema JSON|

## 星数曲线

```mermaid
xychart-beta
    title "fastcrw/crw 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1279 --> 1420
    line [1290, 1296, 1313, 1316, 1321, 1327, 1336, 1338, 1342, 1345, 1346, 1353, 1359, 1365, 1368, 1371, 1372, 1375, 1378, 1383, 1387, 1391, 1396, 1402, 1405, 1408, 1409]
```

2026-11-24 1,290 → 2026-12-23 1,409（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3d069a41c105` · [字段定义](../../DATASET.md)*
