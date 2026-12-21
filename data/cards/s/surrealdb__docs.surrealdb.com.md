# surrealdb/docs.surrealdb.com

⭐ 124 · MDX · 推送 2026-12-20 · [GitHub](https://github.com/surrealdb/docs.surrealdb.com) · [官网](https://surrealdb.com/docs/surrealdb) · 组织维护

**SurrealDB 与 SurrealDB Agent Memory 的官方文档站点源码**

SurrealDB 官方文档站点，部署于 surrealdb.com/docs，内容覆盖 SurrealDB 及 SurrealDB Agent Memory。站点用 Vike、React 与 Mantine 构建，页面为 src/content 下的 Markdown/MDX 文件。仓库内置大量质检命令：链接检查、SurrealQL 示例测试配置校验、CLI 参考与版本数据比对、多语言 SDK 代码片段类型检查（JS/Python/Go/Rust/PHP）、写作规范检查等。贡献前需阅读 AGENTS.md 中的风格指南与约定。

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

- 页面为 Markdown/MDX 文件，用 Vike + React 构建，需 Bun 1.3+ 与 Node.js 24
- 内置 check:links、check:doc-tests、check:cli-reference 等多条文档质检命令
- 对 JS/Python/Go/Rust/PHP 五种 SDK 的文档代码片段做类型检查或编译校验
- check:content 按机械写作规则检查分支新增内容

## 适用场景

- 为 SurrealDB 文档站点贡献或修订页面
- 在本地运行文档开发服务器预览改动
- 校验 SurrealQL 示例与 SDK 片段的正确性

## 场景标签

 · 领域:数据库/文档

## 证据(README 行号)

> L8:  The documentation for SurrealDB and SurrealDB Agent Memory, served at surrealdb.com/docs.
> L45: The site is built with Vike and React, and its pages are Markdown and MDX files in `src/content`. You need Bun 1.3 

## 星数曲线

```mermaid
xychart-beta
    title "surrealdb/docs.surrealdb.com 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-04", "2026-12-21"]
    y-axis "stars" 120 --> 125
    line [121, 122, 123, 124, 124]
```

2026-11-22 121 → 2026-12-21 124（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `23225b246772` · [字段定义](../../DATASET.md)*
