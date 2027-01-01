# qdrant/landing_page

⭐ 66 · JavaScript · 推送 2026-12-31 · [GitHub](https://github.com/qdrant/landing_page) · 组织维护

**qdrant.tech 官网源码仓库：Hugo 构建的文章与文档站点内容管理指南**

该仓库是 qdrant.tech 落地页的源码，README 面向站点内容贡献者：本地运行需安装 Hugo，开发时另需 Node.js/npm 与 Dart Sass，通过 run.sh 启动并用 hugo serve 预览草稿。内容以 Markdown 文件加 YAML 元数据方式管理，覆盖首页客户 logo 跑马灯、文章退休（retired 元数据、noindex、sitemap/llms.txt 排除）、社交预览图生成（ImageMagick/cwebp）、文档侧边栏（分隔符、外链、引用）以及按产品/版本打标签的机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hugo 站点，Markdown+YAML 元数据管理文章与文档内容
- 文档段落可用 products/version 标签标注适用产品与版本
- 文章退休机制：保留原 URL 与别名，同时 noindex 并从 sitemap/llms.txt 排除
- 脚本生成多尺寸预览图（jpg/webp，1200x630 社交预览）

## 适用场景

- 向 qdrant.tech 提交新文章或文档页面
- 为文档段落标注适用的产品形态与版本
- 归档旧文章但保持原链接可用

## 场景标签

 · 领域:Web/内容管理

## 证据(README 行号)

> L10: - Hugo
> L50: To add new content to the site, you need to add a markdown file to the corresponding directory. The file should hav
> L184: ## Documentation

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/landing_page 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-21", "2026-12-23", "2027-01-01"]
    y-axis "stars" 62 --> 67
    line [63, 64, 65, 66, 66]
```

2026-12-02 63 → 2027-01-01 66（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `913d5ef6e1ea` · [字段定义](../../DATASET.md)*
