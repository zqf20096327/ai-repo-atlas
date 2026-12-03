# fastcrw/crw

⭐ 1,342 · Rust · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/fastcrw/crw) · [官网](https://fastcrw.com) · 个人维护

**给 AI agent 提供网页抓取/爬取/搜索的自托管 Rust 工具**

以单一 Rust 二进制形式运行的网页抓取工具，提供 scrape、crawl、map、search、extract 五类操作，输出 markdown、HTML、链接、截图或结构化 JSON。API 与 Firecrawl 兼容（/scrape、/crawl、/search），可通过托管云或本地自托管两种方式运行，云服务提供托管代理、JS 渲染与搜索，并提供免费额度。附带 Python/Node SDK、CLI 以及 MCP server 安装器，可自动注册到已配置的 AI 编码工具。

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

- Firecrawl 兼容 API（/scrape、/crawl、/search），提供迁移指南
- 单一二进制运行，README 称本地运行空闲内存约 14 MB
- MCP server 可自动注册到已检测到的 AI 编码工具
- 提供 CLI、Python SDK、Node.js SDK 三种使用入口

## 适用场景

- 为 AI agent 提供网页抓取与搜索的 MCP 工具
- 自托管替代方案获取页面 markdown 与结构化数据
- 批量爬取站点并收集 URL 映射

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8:  Run it locally as a small Rust binary or use the managed API.
> L131: ### MCP for AI agents
> L143: ||Managed API|Local / self-hosted|

## 星数曲线

```mermaid
xychart-beta
    title "fastcrw/crw 星数(近 25 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 1158 --> 1358
    line [1197, 1200, 1204, 1174, 1237, 1241, 1244, 1250, 1253, 1255, 1260, 1263, 1272, 1277, 1282, 1286, 1290, 1296, 1313, 1316, 1321, 1327, 1336, 1338, 1342]
```

2026-10-31 1,197 → 2026-12-03 1,342（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `f59e674a3f34` · [字段定义](../../DATASET.md)*
