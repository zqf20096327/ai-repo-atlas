# qdrant/landing_page

⭐ 64 · JavaScript · 推送 2026-12-17 · [GitHub](https://github.com/qdrant/landing_page) · 组织维护

**qdrant.tech 官网与文档站的源码，基于 Hugo 构建**

该仓库是 Qdrant 官网（qdrant.tech）的站点源码，使用 Hugo 静态站点生成器配合自研主题构建，需安装 Hugo、Node.js、npm 与 Dart Sass。内容管理通过向对应目录添加带元数据头的 Markdown 文件完成，覆盖文章、文档页、Learn 门户等；提供预览图生成脚本（依赖 ImageMagick/cwebp）、产品与版本标签机制、文档侧边栏管理及文章退役归档流程。合并到 master 分支后自动部署上线。面向参与官网与文档维护的贡献者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hugo + npm 工作流，./run.sh 本地运行，合并 master 后自动部署
- 文档页支持产品/版本标签（products/version 属性）自动渲染适用性说明
- 预览图自动生成脚本，输出 webp/jpg 多尺寸图集
- 文章退役归档机制：保留 URL 与别名，同时输出 noindex 与 sitemap 排除

## 适用场景

- 为 Qdrant 官网撰写或修改文章与文档页面
- 本地预览官网改动后提交 pull request
- 批量生成文档页与文章的社交媒体预览图

## 场景标签

 · 领域:网站/内容管理

## 证据(README 行号)

> L1: # Index
> L50: To add new content to the site, you need to add a markdown file to the corresponding directory. The file should hav
> L280: The Learn portal (`/learn/`) groups four resources: Guides, Tutorials & Examples, Courses, and Technical Articles,

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/landing_page 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-10", "2026-12-18"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-19 63 → 2026-12-18 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `697e28c863c3` · [字段定义](../../DATASET.md)*
