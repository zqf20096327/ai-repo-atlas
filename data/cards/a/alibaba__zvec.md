# alibaba/zvec

⭐ 16,357 · C++ · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/alibaba/zvec) · [官网](https://zvec.org) · 组织维护 · 中文 README

**嵌入式进程内向量数据库：为应用提供本地相似度检索**

以库形式直接嵌入应用的向量数据库，提供毫秒级向量相似度检索，覆盖稠密/稀疏向量、多向量查询与多种索引类型（HNSW/IVF/DiskANN/Flat 等），并可从内存扩展到磁盘。内置基于关键词的全文检索，支持向量、全文与结构化过滤的混合查询；通过 WAL 实现崩溃恢复，支持多进程并发读。官方维护 C/C++、Python、Node.js、Go、Rust、Java、Dart 等多语言 SDK，支持 Linux/macOS/Windows/Android/iOS，无需服务器部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.0 天,年发版 12,35 位贡献者
- 涨星:近 1 天 **+4**(自 20261016 起算)
- 安装:pypi 包 `zvec` 月下载 30,918
- 平台:WINDOWS / MACOS / LINUX / ANDROID / IOS · 协议:—

## 能力要点

- 进程内嵌入，纯本地运行，无需服务器与配置
- 稠密+稀疏向量、混合检索（向量+全文+结构化过滤）
- WAL 崩溃恢复，多进程并发读
- 多语言官方 SDK，跨服务器/桌面/移动/边缘平台

## 适用场景

- 为 RAG 应用提供本地向量检索存储
- 在边缘设备或移动端内嵌相似度搜索
- 结合全文与向量做混合搜索
- 为 AI agent 提供本地记忆存储

## 场景标签

`向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Zvec** is an open-source, in-process vector database — lightweight, lightning-fast, and designed to embed directl
> L41: - **Hybrid Search**: Fuse vector similarity, full-text search, and structured filters in a single query for precise
> L44: - **Runs Anywhere**: As an in-process library, Zvec runs wherever your code runs — notebooks, servers, CLI tools, o

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/zvec 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 16251 --> 16366
    line [16260, 16265, 16268, 16273, 16275, 16274, 16281, 16289, 16296, 16300, 16302, 16304, 16307, 16315, 16322, 16320, 16318, 16321, 16323, 16337, 16341, 16350, 16351, 16357]
```

2026-11-18 16,260 → 2026-12-17 16,357（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4336edb90444` · [字段定义](../../DATASET.md)*
