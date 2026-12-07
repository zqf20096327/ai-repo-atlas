# surrealdb/docs.surrealdb.com

⭐ 124 · HTML · 推送 2026-12-05 · [GitHub](https://github.com/surrealdb/docs.surrealdb.com) · [官网](https://surrealdb.com/docs/surrealdb) · 组织维护

**SurrealDB 及其 Agent Memory 的官方文档站点源码**

SurrealDB 与 SurrealDB Agent Memory 的文档站点，部署于 surrealdb.com/docs，用 Vike、React 和 Mantine 构建，页面为 src/content 下的 Markdown/MDX 文件。README 面向文档贡献者：给出 Bun/Node 环境要求与本地启动命令，并提供一系列质量检查脚本，包括内部链接检查、SurrealQL 示例测试配置校验、多语言 SDK 代码片段的类型/编译校验（JS/Python/Go/Rust/PHP）、内容写作规则与页面陈旧度报告等，另支持生成 llms.txt 供 agent 读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Vike + React + Mantine，页面为 Markdown/MDX 文件
- 多语言 SDK 片段校验：JS/Python/Go/Rust/PHP 代码块逐块编译或类型检查
- 链接、SurrealQL 示例、协议页与版本一致性的批量检查命令
- bun run generate:llms 生成 llms.txt

## 适用场景

- 为 SurrealDB 文档贡献或修订页面
- 本地运行并预览文档站点
- 用 llms.txt 让编码 agent 读取文档内容

## 场景标签

 · 领域:数据库/开发者文档

## 证据(README 行号)

> L8:  The documentation for SurrealDB and SurrealDB Agent Memory, served at surrealdb.com/docs.
> L45: The site is built with Vike and React, and its pages are Markdown and MDX files in `src/content`. You need Bun 1.3 
> L95: |`bun run generate:llms`|After a page is added, moved or renamed, or its `description` changes. Writes `public/llms

## 星数曲线

```mermaid
xychart-beta
    title "surrealdb/docs.surrealdb.com 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-23", "2026-11-26", "2026-12-04", "2026-12-07"]
    y-axis "stars" 120 --> 125
    line [121, 122, 123, 124, 124]
```

2026-11-07 121 → 2026-12-07 124（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `930b834bb6e0` · [字段定义](../../DATASET.md)*
