# alibaba/zvec

⭐ 16,337 · C++ · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/alibaba/zvec) · [官网](https://zvec.org) · 组织维护 · 中文 README

**嵌入式进程内向量数据库，为应用提供相似度检索**

Zvec 是一个嵌入应用内部运行的向量数据库，无需独立服务进程。功能覆盖稠密与稀疏向量检索、全文检索及混合查询，索引类型包括 HNSW、IVF、DiskANN、Flat 等，支持 WAL 持久化与多进程并发读。提供 C/C++、Python、Node.js、Go、Rust、Java、Dart、.NET、Elixir 等 SDK，跨 Linux、macOS、Windows、Android、iOS 运行。官方另提供 zvec-grep 搜索 CLI 与 Zvec Studio 可视化工具。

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

- 稠密+稀疏向量、全文检索与结构化过滤的混合查询
- WAL 持久化，进程崩溃或断电后数据不丢失
- 多进程并发读，支持 notebooks、服务器、CLI 与边缘设备
- 官方维护多语言 SDK，另有社区 .NET/Elixir 绑定

## 适用场景

- 在应用内嵌相似度检索，无需部署独立数据库服务
- 为 RAG 或 Agent 记忆系统存储与检索向量
- 在移动或边缘设备上运行本地向量检索

## 场景标签

`向量数据库` `语义搜索` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Zvec** is an open-source, in-process vector database — lightweight, lightning-fast, and designed to embed directl
> L40: - **Full-Text Search (FTS)**: Native keyword-based full-text search — query string fields with natural-language or 

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/zvec 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 16221 --> 16347
    line [16231, 16235, 16242, 16244, 16250, 16260, 16265, 16268, 16273, 16275, 16274, 16281, 16289, 16296, 16300, 16302, 16304, 16307, 16315, 16322, 16320, 16318, 16321, 16323, 16337, 16337]
```

2026-11-12 16,231 → 2026-12-11 16,337（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `949b8ad217d4` · [字段定义](../../DATASET.md)*
