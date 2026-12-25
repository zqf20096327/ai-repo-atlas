# qdrant/landing_page

⭐ 66 · JavaScript · 推送 2026-12-24 · [GitHub](https://github.com/qdrant/landing_page) · 组织维护

**Qdrant 官网（qdrant.tech）的 Hugo 内容源码与维护指南**

qdrant.tech 官网的源码仓库，基于 Hugo 静态站点生成器构建。README 面向网站内容贡献者：说明本地运行方式（run.sh，端口 1313）、文章与文档的 markdown 目录结构和元数据格式、客户 logo 跑马灯的更新步骤、文章预览图的生成脚本（需 ImageMagick 与 cwebp）、文档侧边栏的隔断/外链/引用配置，以及按产品与版本标注文档章节的标签机制。合并到 master 后自动部署上线。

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

- Hugo 本地运行与草稿预览（hugo serve -D）
- 文章/文档 markdown 目录结构与元数据规范
- 预览图自动生成脚本（jpg/webp 多尺寸输出）
- 文档章节的产品/版本标签机制（products/version 属性）

## 适用场景

- 为 qdrant.tech 网站撰写或修改文章与文档
- 为文章和文档页生成社交分享预览图
- 维护官网首页客户与合作伙伴 logo 展示

## 场景标签

 · 领域:网站/内容发布

## 证据(README 行号)

> L10: - Hugo
> L50: To add new content to the site, you need to add a markdown file to the corresponding directory. The file should hav
> L54: If you want to make your changes live, you need to merge your pull request to the `master` branch. After that, the 

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/landing_page 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 62 --> 67
    line [63, 64, 65, 66, 66]
```

2026-11-26 63 → 2026-12-25 66（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4f828c7c308a` · [字段定义](../../DATASET.md)*
