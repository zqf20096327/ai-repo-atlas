# surrealdb/docs.surrealdb.com

⭐ 124 · MDX · 推送 2026-12-23 · [GitHub](https://github.com/surrealdb/docs.surrealdb.com) · [官网](https://surrealdb.com/docs/surrealdb) · 组织维护

**SurrealDB 官方文档站点的源码仓库，供开发者查阅与贡献文档**

该仓库是 surrealdb.com/docs 页面的源码，内容覆盖 SurrealDB 与 SurrealDB Agent Memory 的文档。站点用 Vike、React 与 Mantine 构建，页面为 src/content 下的 Markdown/MDX 文件；构建需要 Bun 1.3+ 与 Node.js 24。仓库附带一组质量检查脚本：内部链接检查、SurrealQL 示例测试配置校验、多语言 SDK 代码片段（JS/Python/Go/Rust/PHP）的类型检查、关键词与功能覆盖报告等。贡献规范位于 AGENTS.md。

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

- 文档页面为 Markdown/MDX，托管于 surrealdb.com/docs
- 提供链接检查、CLI 参考校验、SDK 片段类型检查等十余个 QA 脚本
- 内置文档搜索抓取文本校验（check:search-text）
- 贡献前需阅读 AGENTS.md 的风格与规范说明

## 适用场景

- 查阅 SurrealDB 及其 Agent Memory 的官方文档
- 为 SurrealDB 文档提交修改或新增页面
- 本地运行文档站点预览改动效果

## 场景标签

 · 领域:数据库/开发者文档

## 证据(README 行号)

> L8:  The documentation for SurrealDB and SurrealDB Agent Memory, served at surrealdb.com/docs.
> L45: The site is built with Vike and React, and its pages are Markdown and MDX files in `src/content`. You need Bun 1.3 

## 星数曲线

```mermaid
xychart-beta
    title "surrealdb/docs.surrealdb.com 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-24"]
    y-axis "stars" 121 --> 125
    line [122, 123, 124, 124]
```

2026-11-25 122 → 2026-12-24 124（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8f618f8fc475` · [字段定义](../../DATASET.md)*
