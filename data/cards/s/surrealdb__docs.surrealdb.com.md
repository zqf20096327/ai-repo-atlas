# surrealdb/docs.surrealdb.com

⭐ 124 · MDX · 推送 2026-12-17 · [GitHub](https://github.com/surrealdb/docs.surrealdb.com) · [官网](https://surrealdb.com/docs/surrealdb) · 组织维护

**SurrealDB 与 Agent Memory 的官方文档站点源码**

该仓库是 surrealdb.com/docs 文档站点的构建源码，内容覆盖 SurrealDB 与 SurrealDB Agent Memory。站点以 Vike + React + Mantine 构建，页面为 src/content 下的 Markdown/MDX 文件。仓库提供一套内容质量检查命令，包括内部链接检查、SurrealQL 示例测试配置核对、CLI 参考与版本历史比对、多语言 SDK 代码片段类型检查（Python/Go/Rust/PHP/JS）以及重复页面检测。构建需要 Bun 1.3+ 与 Node.js 24。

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

- 文档站以 Vike 与 React 构建，页面为 Markdown/MDX 文件
- 内置多类内容质量检查命令（链接、SurrealQL 示例、CLI 参考、SDK 片段类型检查等）
- Python/PHP 片段检查依赖 Pyright 与 Composer Docker 镜像
- AGENTS.md 提供风格指南与贡献约定，支持人工或编码代理贡献

## 适用场景

- 为 SurrealDB 文档贡献或修改页面
- 在本地运行文档站预览修改效果
- 用检查命令核对文档与发布版本的一致性

## 场景标签

 · 领域:数据库/开发者文档

## 证据(README 行号)

> L8:  The documentation for SurrealDB and SurrealDB Agent Memory, served at surrealdb.com/docs.
> L45: The site is built with Vike and React, and its pages are Markdown and MDX files in `src/content`. You need Bun 1.3 

## 星数曲线

```mermaid
xychart-beta
    title "surrealdb/docs.surrealdb.com 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-12-04", "2026-12-18"]
    y-axis "stars" 120 --> 125
    line [121, 122, 123, 124, 124]
```

2026-11-19 121 → 2026-12-18 124（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e8322af35377` · [字段定义](../../DATASET.md)*
