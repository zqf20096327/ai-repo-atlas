# fastcrw/crw

⭐ 1,405 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/fastcrw/crw) · [官网](https://fastcrw.com) · 组织维护

**面向 AI agent 的 Rust 网页抓取/爬取/搜索 API，兼容 Firecrawl**

用 Rust 实现的网页抓取与搜索工具：单一引擎支持 scrape、crawl、map、search、extract 五种操作，可将 URL 转为 markdown、HTML、链接、截图或结构化 JSON。提供 CLI、Python SDK、Node SDK、REST API 与 MCP server，可本地自托管或使用托管云服务。安装脚本可自动把 MCP server 注册到已配置的 AI 编码工具，密钥集中存于单一配置文件。macOS 与 Linux 均支持 Intel 和 ARM。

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

- scrape/crawl/map/search/extract 单引擎覆盖五种操作
- 提供 MCP server，可自动注册到已配置的 AI 编码工具
- 支持 CLI、Python SDK、Node SDK 与 REST API 多种接入方式
- 单二进制本地运行，可自托管或使用托管云

## 适用场景

- 给 AI agent 提供网页抓取与搜索的 MCP 工具
- 把网站内容批量转成 markdown 供 LLM 使用
- 自托管场景下私有化部署抓取服务

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L6:  JSON with one engine for search, scrape, map, crawl, and extract.
> L134: ### MCP for AI agents
> L146: ||Managed API|Local / self-hosted|

## 星数曲线

```mermaid
xychart-beta
    title "fastcrw/crw 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1275 --> 1416
    line [1286, 1290, 1296, 1313, 1316, 1321, 1327, 1336, 1338, 1342, 1345, 1346, 1353, 1359, 1365, 1368, 1371, 1372, 1375, 1378, 1383, 1387, 1391, 1396, 1402, 1405]
```

2026-11-22 1,286 → 2026-12-21 1,405（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b87d1e46d2ff` · [字段定义](../../DATASET.md)*
