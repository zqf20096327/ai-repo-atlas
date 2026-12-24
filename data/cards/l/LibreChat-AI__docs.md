# LibreChat-AI/docs

⭐ 711 · MDX · MIT · 推送 2026-12-23 · [GitHub](https://github.com/LibreChat-AI/docs) · [官网](https://www.librechat.ai) · 组织维护

**LibreChat 文档、博客与更新日志的官方文档站点源码**

本仓库是 LibreChat（开源自托管 AI 聊天平台）的官方网站源码，承载文档、博客与更新日志，以 Next.js + Fumadocs 构建，内容用 MDX 编写。提供基于 Orama 的客户端全文搜索（按语言预建索引）、14 种语言的翻译、内页 Ask AI 助手（Vercel AI SDK + OpenRouter）以及版本化的文档归档机制（归档快照从 v0.8.2 起）。本地运行需 Node.js 22–24 与 pnpm，克隆后 pnpm 安装并启动于 3333 端口；应用本体位于另一仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Next.js 16 + Fumadocs + MDX 构建的文档站，含博客与更新日志
- Orama 客户端全文搜索，各语言预建静态索引，含 CJK 等分词器
- 14 种语言的翻译工作流，英文为源文件
- 文档版本归档机制：每个发布版本生成冻结快照并可切换

## 适用场景

- 查阅与搜索 LibreChat 各版本的安装、配置与部署文档
- 通过翻译工作流为文档贡献新的语言版本
- 搭建并本地运行 librechat.ai 文档站点

## 场景标签

 · 领域:开发者文档/文档基础设施

## 证据(README 行号)

> L7:  The official documentation, blog, and changelog for
> L44: This repository powers **www.librechat.ai**: the docs, guides, blog, and changelog for LibreChat. It is a Next.js a
> L52: - 📚 **Complete documentation** covering setup, configuration, deployment, and every LibreChat feature.

## 星数曲线

```mermaid
xychart-beta
    title "LibreChat-AI/docs 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 702 --> 712
    line [703, 704, 705, 704, 705, 707, 708, 709, 710, 711, 710, 711]
```

2026-11-25 703 → 2026-12-24 711（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a2fc61fcf5b5` · [字段定义](../../DATASET.md)*
