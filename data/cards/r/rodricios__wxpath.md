# rodricios/wxpath

⭐ 109 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/rodricios/wxpath) · 个人维护

**声明式 XPath 网页爬取语言，供开发者抓取网页数据**

基于 Python 3.10+ 的声明式网络爬虫库：用 XPath 表达式同时描述遍历（url(...) 与 ///url(...) 操作符）与提取，引擎负责并发调度、URL 去重与流式输出。提供同步/异步（asyncio/aiohttp）、CLI 与 Textual TUI 三种使用方式，默认支持 XPath 3.1，可通过可选依赖接入 Playwright 处理 JavaScript 页面、sqlite/redis 做持久化缓存。默认遵守 robots.txt 并内置节流。项目自述处于早期开发阶段，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单条 XPath 表达式描述爬取遍历与数据提取
- asyncio/aiohttp 优先，支持流式与并发请求
- 默认 XPath 3.1（elementpath），支持 maps/arrays
- CLI、TUI、JSONLWriter 钩子与 sqlite/redis 缓存后端

## 适用场景

- 为 RAG 系统从网页提取结构化 JSON 语料
- 递归爬取维基类站点并按字段抽取信息
- 终端里交互式测试爬取表达式并导出数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L38: **wxpath** is a declarative web crawler where traversal is expressed directly in XPath. Instead of writing imperati
> L77: ### RAG-Ready Output
> L79: Extract clean, structured JSON hierarchies directly from the graph - feed your LLMs signal, not noise. Refer to Lan

## 星数曲线

```mermaid
xychart-beta
    title "rodricios/wxpath 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 108 --> 111
    line [110, 109, 109]
```

2026-11-24 110 → 2027-01-01 109（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ae9d7e4c4141` · [字段定义](../../DATASET.md)*
