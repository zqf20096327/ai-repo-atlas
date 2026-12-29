# CacheTrueRain02/pinecone-cli

⭐ 434 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/CacheTrueRain02/pinecone-cli) · [官网](https://cachetruerain02.github.io/pinecone-cli/) · 个人维护

**在终端管理 Pinecone 向量数据库索引与记录的 CLI**

面向 Windows 10/11 的命令行工具，用于管理 Pinecone 向量数据库：通过 `pc index` 子命令列出、创建、描述索引（可固定 dimension 与 metric），通过 `pc records` 子命令执行查询、从 JSONL 批量 upsert、按 ID fetch、按前缀删除与导出到带日期的 JSONL 文件；支持 `pc config` 多环境 profile。README 以虚构检索工程师的日常访谈形式展示工作流，定位为独立的非官方客户端，声明与 Pinecone 厂商无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pc index create/list/describe 管理索引并可写入可复用脚本
- pc records 支持 upsert/fetch/query/delete/export，读写 JSONL
- pc config 按 environment 建立配置 profile
- MIT 许可，状态标注 Stable

## 适用场景

- 用脚本化命令为 RAG 项目重建和整理向量索引
- 在终端批量导入、抽检和导出向量记录
- 多环境下隔离 Pinecone 配置避免误连生产环境

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5:  Pinecone Cli, vector database CLI, index management, record upsert, Windows terminal tool
> L60: Pinecone Cli is a command line client for the Pinecone vector database. Pinecone is a trademark of its respective o

## 星数曲线

```mermaid
xychart-beta
    title "CacheTrueRain02/pinecone-cli 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 11 --> 472
    line [49, 181, 264, 375, 434, 434]
```

2026-12-24 49 → 2026-12-29 434（+385）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ec0c1e18128f` · [字段定义](../../DATASET.md)*
