# m92vyas/llm-reader

⭐ 317 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/m92vyas/llm-reader) · 个人维护

**把网页转为 LLM 友好文本的 Python 库，服务于 RAG 与抓取**

一个 Python 库，提供 url_to_llm_text 一行式调用，将任意网页 URL 或 HTML 源码处理为适合 LLM 输入的文本，重点保留电商抓取所需的商品链接、图片链接与表格信息。底层从 Selenium 切换到 Playwright 以支持异步/并发抓取；支持代码传入、环境变量、配置文件三种代理配置方式，并可屏蔽媒体/字体/跟踪器以节省代理流量；通过 crawl_url 提供带 BFS 深度控制、关键词/正则过滤与失败 URL 报告的全站爬取。以 MIT 许可开源，文档存于 GitHub Wiki。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行式 URL→LLM 文本转换，可拆分 get_page_source 与 get_processed_text 两步使用
- Playwright 并发抓取与三种代理配置方式（代码/环境变量/YAML 或 JSON 配置文件）
- crawl_url 全站爬取：BFS 深度/数量控制、URL 过滤、重试与失败 URL 报告
- block_media/block_fonts/block_trackers 节省代理流量

## 适用场景

- 抓取电商页面并提取商品名、链接、图片与价格给 LLM
- 为 RAG 管道预处理网页内容
- 配合代理对目标站点进行全站爬取

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Pre-processing webpage before giving it as input to the LLM improves extraction/scraping accuracy especially if you 
> L5: Use this library to turn any webpage/url to LLM friendly text. Fully open source alternative to firecrawl and jina r
> L131: `llm-reader` also supports full website crawling via `crawl_url` with BFS depth/limit controls, keyword & regex UR

## 星数曲线

```mermaid
xychart-beta
    title "m92vyas/llm-reader 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-21", "2026-12-03", "2026-12-05"]
    y-axis "stars" 313 --> 318
    line [314, 315, 316, 315, 317, 317]
```

2026-11-02 314 → 2026-12-05 317（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `eefa168f4498` · [字段定义](../../DATASET.md)*
