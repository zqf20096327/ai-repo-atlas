# seite-sh/seite

⭐ 31 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/seite-sh/seite) · [官网](https://seite.sh) · 组织维护

**可由编码代理端到端操作的静态站点生成器（Rust 单二进制）**

用 Rust 编写的静态站点生成器，发布为单个二进制文件，无需 Node.js。新建站点时自动为编码代理生成配置：AGENTS.md、/seite 技能和自检 hooks，代理可写内容、设计主题、检查错误、预览并部署。seite 自身不需要 API key 或付费服务；内置全文搜索、社交卡片、RSS/Atom、sitemap、SEO/GEO 元数据、i18n、图片处理，可部署到 GitHub Pages、Cloudflare Pages 或 Netlify，并支持从 WordPress/Ghost/Jekyll/Hugo 导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 Rust 二进制包含构建、搜索、图片处理等功能，无需 Node.js
- 面向七个编码代理生成 AGENTS.md、/seite 技能与自检 hooks
- 生成 llms.txt、每页 .md 副本、JSON-LD 等 AI 可见性产物
- seite audit 提供 SEO/GEO 审计，--json 输出面向代理

## 适用场景

- 让编码代理从零搭建并维护静态网站/博客
- 现有 Hugo/Jekyll/WordPress 站点一键迁移
- 需要 AI 爬虫可见性（llms.txt、markdown 副本）的站点

## 场景标签

 · 领域:Web 开发/静态站点工具

## 证据(README 行号)

> L10: seite is a single-binary static site generator written in Rust. A new site comes set up for your coding agent (Clau
> L14: 1. **Your coding agent runs the site, whichever one you use.** Typed frontmatter schemas, `seite check`, the check 
> L16: 3. **One binary, everything included.** Image resizing and WebP, social cards, full-text search, RSS and Atom feeds

## 星数曲线

```mermaid
xychart-beta
    title "seite-sh/seite 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-12-12"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-13 29 → 2026-12-12 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `0cded29f3f00` · [字段定义](../../DATASET.md)*
