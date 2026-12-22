# qdrant/landing_page

⭐ 65 · JavaScript · 推送 2026-12-21 · [GitHub](https://github.com/qdrant/landing_page) · 组织维护

**qdrant.tech 官网的内容管理与本地运行指南**

该仓库是 qdrant.tech 网站的源码与内容管理手册：基于 Hugo 静态站点生成器搭建，依赖 Node.js/npm 管理主题资源，通过 run.sh 本地启动预览。README 覆盖文章与文档页的 Markdown 元数据规范、客户 Logo 走马灯维护、文章退役（retired）时的链接与 SEO 处理、预览图生成脚本（依赖 ImageMagick 与 cwebp），以及文档侧边栏与产品/版本标签系统。贡献者需通过分支加 Pull Request 合并到 master 触发自动部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hugo 静态站点，./run.sh 本地预览，合并 master 后自动部署
- 文章退役机制：保留原 URL 与别名，同时输出 noindex、排除 sitemap 与 llms.txt
- 文档页支持 products/version 标签，构建时校验未知或格式错误的标签
- ImageMagick+cwebp 脚本批量生成文章与文档的社交预览图

## 适用场景

- 为 qdrant.tech 撰写或修改文章与文档页面
- 维护官网客户 Logo 走马灯与侧边栏结构
- 将过时文章归档而不破坏外部链接

## 场景标签

 · 领域:网站/内容管理

## 证据(README 行号)

> L1: # Index
> L10: - Hugo
> L29: ```

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/landing_page 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 62 --> 66
    line [63, 64, 65, 65]
```

2026-11-23 63 → 2026-12-22 65（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `af9ded2f4516` · [字段定义](../../DATASET.md)*
