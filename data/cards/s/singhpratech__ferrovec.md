# singhpratech/ferrovec

⭐ 18 · TypeScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/singhpratech/ferrovec) · [官网](https://singhpratech.github.io/ferrovec/) · 个人维护

**浏览器内持久化向量库：为前端应用提供离线语义搜索**

Rust 编写并编译为 WASM 的浏览器内 HNSW 向量库：索引持久化到 OPFS，通过 Web Locks + BroadcastChannel 单写者选举保持多标签页一致；提供校验和快照与写前日志的崩溃安全存储、增量插入与 db.compact() 压缩，内置 transformers.js 自动嵌入（首次需下载约 23MB 模型，此后可离线运行）。发布为 crates.io Rust crate 与 npm 包，附带 LangChain.js 适配器、本地 RAG 示例及一个地址栏语义搜索的 Chrome 扩展 Ferrovec Retrace。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 索引持久化到 OPFS，刷新后无需重新嵌入
- 多标签页单写者选举，共享一致存储
- 校验和快照 + 写前日志，发布过 kill-the-tab 崩溃测试（1,000 次循环 × 2 浏览器）
- 内置 MiniLM 自动嵌入，支持本地模型文件离线运行与 Manifest V3 扩展

## 适用场景

- 本地优先笔记/日志/PKM 工具中对已写内容做语义搜索
- 文档不出设备的隐私 RAG 场景
- 浏览器扩展中保存已读页面历史并从地址栏检索
- 无后端的离线 PWA 或信息亭设备的向量存储

## 场景标签

`RAG` `语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: **The in-browser vector store that _remembers_.** A Rust→WASM HNSW engine that persists to disk (OPFS) and stays con
> L38: > **Status — both registries are on `0.6.0`.** crates.io `0.6.0` ships the Rust core (**M1**), WASM boundary (**M2*
> L53: - **Privacy-bound RAG.** Chat-with-your-documents for legal, HR, health, or internal docs where nothing may leave t

## 星数曲线

```mermaid
xychart-beta
    title "singhpratech/ferrovec 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0f268d324f55` · [字段定义](../../DATASET.md)*
