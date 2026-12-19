# RustXNG/RustXNG

⭐ 1,029 · Rust · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/RustXNG/RustXNG) · [官网](https://xng.sahen.site/) · 组织维护

**面向 AI agent 的自托管元搜索与网页抓取服务**

以 Rust 编写的单二进制元搜索与网页内容抽取基础设施：将多个搜索源结果合并为统一排序列表，并通过 /scrape、/crawl、/map、/extract 端点将页面转为 Markdown、链接、记录与元数据。同时提供 HTTP JSON API 与只读 MCP 工具（search/read_page/scrape_page），支持 Tantivy 本地索引与 Wikipedia dump 导入。默认绑定回环地址、遵守 robots.txt，提供 standard/clean/full 三种搜索档位配置。基于 SearXNG 的设计与引擎行为构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多源结果合并为统一排序列表，含每引擎状态与挂起报告
- 提供 HTTP 与 MCP（stdio/Streamable HTTP）两种接口，只读 search/read_page/scrape_page 工具
- Tantivy 本地索引支持无外部请求的离线搜索（clean 档位）
- 隐私机制：回环绑定、无外呼、遵守 robots.txt（RFC 9309）、公网地址检查

## 适用场景

- 为 AI agent 提供带 MCP 接口的搜索与网页读取工具
- 自托管搜索服务并将网页内容转为结构化文本用于 RAG
- 仅依赖本地爬取索引与 Wikipedia dump 做离线搜索

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L11: RustXNG merges results from independent search providers into one ranked list, then fetches and extracts page conte
> L20: |MCP|Read-only `search`, `read_page` and `scrape_page` tools over stdio or Streamable HTTP.|

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 10 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 973 --> 1034
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011, 1029]
```

2026-11-16 978 → 2026-12-19 1,029（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b399a23ca034` · [字段定义](../../DATASET.md)*
