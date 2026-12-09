# surrealdb/docs.surrealdb.com

⭐ 124 · HTML · 推送 2026-12-08 · [GitHub](https://github.com/surrealdb/docs.surrealdb.com) · [官网](https://surrealdb.com/docs/surrealdb) · 组织维护

**SurrealDB 官方文档站：构建、校验与贡献文档的工具链**

SurrealDB 与 SurrealDB Agent Memory 的官方文档站点源码，部署于 surrealdb.com/docs。站点以 Vike + React 构建，页面为 Markdown/MDX 文件，需 Bun 1.3+ 与 Node.js 24 构建运行。除常规 dev/build 外，提供一组 qa 脚本：链接检查、SurrealQL 示例测试配置校验、CLI/函数/协议页面与版本数据比对、各语言 SDK（JS/Python/Go/Rust/PHP）代码片段的类型检查或编译，以及写作规则与内容陈旧度检查。贡献规范记录在 AGENTS.md。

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

- Markdown/MDX 页面 + Vike/React 站点构建
- 多语言 SDK 片段自动类型检查/编译校验（JS/Python/Go/Rust/PHP）
- 内部链接、版本徽章、SDK 页面一致性等十余项 qa 脚本
- generate:llms 生成 public/llms.txt

## 适用场景

- 本地构建和预览 SurrealDB 官方文档
- 为文档贡献 SurrealQL 示例并自动校验其正确性
- 用脚本排查文档中的坏链、版本不一致与陈旧页面

## 场景标签

 · 领域:数据库/开发者文档

## 证据(README 行号)

> L8:  The documentation for SurrealDB and SurrealDB Agent Memory, served at surrealdb.com/docs.
> L45: The site is built with Vike and React, and its pages are Markdown and MDX files in `src/content`. You need Bun 1.3 

## 星数曲线

```mermaid
xychart-beta
    title "surrealdb/docs.surrealdb.com 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-23", "2026-11-26", "2026-12-04", "2026-12-09"]
    y-axis "stars" 120 --> 125
    line [121, 122, 123, 124, 124]
```

2026-11-10 121 → 2026-12-09 124（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ff53e8361d8d` · [字段定义](../../DATASET.md)*
