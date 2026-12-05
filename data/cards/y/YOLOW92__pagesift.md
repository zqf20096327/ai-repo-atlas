# YOLOW92/pagesift

⭐ 321 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/YOLOW92/pagesift) · [官网](https://pagesift.tech) · 个人维护

**自托管的网页/文档本地采集解析引擎，供 AI 管道取用**

单一 Rust 二进制将网页、上传文档、归档与受监控源转为 Markdown、schema JSON、溯源 DataGraph、预算约束的 ContextPack 与可验证的 Resolve 结论。兼容 Firecrawl v1/v2 与 Jina Reader HTTP API，提供 CLI、MCP、Python/Node 包与 C ABI；解析含 PDF/Office/OCR 与 373 种代码语言。运行不需 Python/JVM/Node worker；LLM 与 NVIDIA GPU OCR 为可选挂载。Apache-2.0 或商业许可。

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

- 单一 Rust 二进制提供 CLI/HTTP/MCP/FFI 多接口，无需 Python/JVM/Node worker
- Firecrawl v1/v2 与 Jina Reader API 兼容层，self-hosted 部署
- layout-aware 解析：PDF/Office/OCR（PP-OCRv6，CPU/GPU 可选）、373 种代码语言
- DataGraph 溯源与 ContextPack 预算编译输出

## 适用场景

- 为 LLM/RAG 管道抓取并解析网页与 PDF 生成 Markdown 与分块
- 通过 MCP 把网页抓取与解析接入 Claude 等 agent 客户端
- 持续监控网页源变更并维护证据图谱
- 以 Docker Swarm 集群自托管采集服务

## 场景标签

`网页抓取` `文档解析` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L21: `pagesift` turns live web pages, uploaded binary documents, archives, and long-lived monitored sources into clean M
> L23: Drop-in or companion for: **Firecrawl** (self-hosted v1/v2 API), **Jina Reader** (`/r/` and `/s/`), **Crawl4AI**, *

## 星数曲线

```mermaid
xychart-beta
    title "YOLOW92/pagesift 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 31 --> 347
    line [182, 57, 255, 262, 263, 267, 271, 272, 274, 276, 279, 283, 285, 291, 299, 303, 308, 311, 314, 315, 320, 321, 321]
```

2026-11-02 182 → 2026-12-05 321（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4f1164792ded` · [字段定义](../../DATASET.md)*
