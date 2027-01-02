# lancedb/lancedb

⭐ 12,181 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lancedb/lancedb) · [官网](https://lancedb.com/docs) · 组织维护

**给 AI 团队做多模态数据存储、检索与训练数据管理的嵌入式库**

基于开放 Lance 列式文件格式的多模态数据湖库，核心以 Rust 实现，提供 Python、TypeScript、Rust SDK 与 REST API；以嵌入方式随应用进程运行（类似 SQLite），数据存于本地磁盘或对象存储。在版本化表中存储图像、视频、音频、文本、嵌入与元数据，支持不重写数据添加特征列、向量/全文/混合检索（SQL 过滤）、版本时间回溯，以及通过 StreamingDataset 向 PyTorch 流式输出训练批次。另设商业版 LanceDB Enterprise 提供分布式索引、搜索与作业等生产级能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌入式运行，数据存于本地磁盘或对象存储，Apache 2.0 开源
- 同一张表支持向量、全文与混合检索，可加 SQL 过滤
- 不重写数据即可添加特征列，表版本可时间回溯
- StreamingDataset 将打乱分批数据直接流入 PyTorch

## 适用场景

- 为多模态 AI 应用存储与检索图像/视频/文本及嵌入向量
- 管理训练数据的版本与实验可复现性
- 把数据集直接流式喂给 PyTorch 训练流程
- 基于已有 Lance 格式数据集做搜索与整理

## 场景标签

`向量数据库` `语义搜索` `推荐系统` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L14: LanceDB is the multimodal lakehouse for AI, where teams store, generate features, search, and curate the data that 
> L18: The core is written in Rust, with SDKs for Python, TypeScript and Rust. LanceDB Embedded is open source and runs in

## 星数曲线

```mermaid
xychart-beta
    title "lancedb/lancedb 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12011 --> 12194
    line [12026, 12035, 12041, 12046, 12048, 12054, 12066, 12071, 12078, 12080, 12086, 12090, 12096, 12102, 12107, 12113, 12119, 12122, 12127, 12140, 12145, 12149, 12156, 12173, 12179, 12179]
```

2026-12-03 12,026 → 2027-01-02 12,179（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1b784b23014e` · [字段定义](../../DATASET.md)*
