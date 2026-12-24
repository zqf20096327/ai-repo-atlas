# iiinno/RustScrapling

⭐ 140 · Rust · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/iiinno/RustScrapling) · [官网](https://iiinno.github.io/RustScrapling/) · 个人维护

**单二进制 Rust 网页抓取与 AI 研究引擎，面向 AI agent**

Scrapling v0.5 的 Rust 重实现：单二进制提供 14 条采集命令，覆盖分层 HTTP/浏览器抓取（HTTP→浏览器→有头自动升级）、CSS/XPath 选择器、站点爬虫、常驻 daemon 与 MCP server（16 工具）。面向人类与 AI agent 设计：默认输出版本化 JSON、带类型的 JSON 错误、自动清除隐藏提示注入文本、生成版本匹配的 SKILL.md。预编译档案静态链接 libxml2，无运行时系统库；浏览器层使用 Chrome，可选 Lightpanda。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 14 条采集命令，`--version` 冷启动最小 3.31 ms
- HTTP→浏览器→有头自动升级与按主机学习的 daemon
- 16 工具 MCP server（MCP 2026-07-28）与 SKILL.md 生成
- 自动清除隐藏提示注入文本，输出版本化 JSON

## 适用场景

- 为 AI agent / MCP 客户端提供网页抓取工具服务
- 抓取需要 WAF 过关或登录态保持的站点
- 把网页内容转为干净的 Markdown 供 agent 使用
- 结构变化后自适应重新定位页面元素

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L12:  Single-binary Rust web &amp; AI research engine — 14 acquisition commands, zero-DOM SSR hydration, AXTree, MCP 202
> L30: **RustScrapling** (`rustscrapling`, short alias `rscr`) is a single-binary web fetcher, AI research engine, and ext
> L42: |Connect to AI coding agents & MCP clients|`rustscrapling mcp` / `rscr skills get --compact`|Runs the 16 MCP tools 

## 星数曲线

```mermaid
xychart-beta
    title "iiinno/RustScrapling 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 128 --> 141
    line [129, 134, 136, 138, 140]
```

2026-12-17 129 → 2026-12-24 140（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c07b8f696bd9` · [字段定义](../../DATASET.md)*
