# YOLOW92/pagesift

⭐ 322 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/YOLOW92/pagesift) · [官网](https://pagesift.tech) · 个人维护 · 中文 README

**给开发者的本地优先 Rust 网页与文档抓取解析引擎**

单个自托管 Rust 二进制，将网页、上传文档、压缩包与长期监控源转换为 Markdown、schema 校验 JSON、DataGraph 关系、ContextPack 证据与 Resolve 结论。接口覆盖 CLI、Firecrawl v1/v2 兼容 HTTP API、Jina Reader、MCP 服务器、Python/Node.js 包、C ABI 与 Rust crate。内置 SSRF 防护、robots.txt 限速、cgroup 线程限额与内存压力分级治理；LLM（含 NVIDIA GPU OCR）仅在用户配置时接入，核心流程不依赖 Python/JVM/Node。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制提供 CLI、Firecrawl/Jina 兼容 API、MCP、Python、Node.js、C ABI 六类入口
- 覆盖 PDF/Office/电子书/邮件/压缩包/SQLite/CSV/373 种代码语言及 WARC 输入
- DataGraph 溯源、ContextPack 预算编译与 Resolve 七层核验输出
- cgroup CPUQuota 线程限额与四级内存压力治理

## 适用场景

- 把网页和本地文档批量转成 Markdown 或 RAG 分块供下游使用
- 为 LLM 应用提供带出处与冲突标记的证据图谱
- 对长期监控源做增量同步与变更告警
- 通过 MCP 在 agent 中调用抓取、图谱查询与核验工具

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Local-first Rust web & document ingestion engine — native YOLOW parsers, cgroup-aware adaptive resource governance
> L21: `pagesift` turns live web pages, uploaded binary documents, archives, and long-lived monitored sources into clean M
> L23: Drop-in or companion for: **Firecrawl** (self-hosted v1/v2 API), **Jina Reader** (`/r/` and `/s/`), **Crawl4AI**, *

## 星数曲线

```mermaid
xychart-beta
    title "YOLOW92/pagesift 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 31 --> 348
    line [57, 255, 262, 263, 267, 271, 272, 274, 276, 279, 283, 285, 291, 299, 303, 308, 311, 314, 315, 320, 321, 322, 322]
```

2026-11-07 57 → 2026-12-07 322（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7c4b68008c20` · [字段定义](../../DATASET.md)*
