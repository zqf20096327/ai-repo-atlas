# qdrant/landing_page

⭐ 63 · SCSS · 推送 2026-11-29 · [GitHub](https://github.com/qdrant/landing_page) · 组织维护

**Qdrant 官网 qdrant.tech 的 Hugo 源码仓库，供贡献者维护站点内容**

该仓库是 qdrant.tech 网站的源码，README 内容为站点本地运行与内容管理指南：使用 Hugo 构建，本地通过 run.sh 启动并访问 localhost:1313；文章与文档以 Markdown 文件加 YAML 元数据组织，支持草稿预览、文章归档（retired 元数据）、产品/版本标签、侧边栏delimiter与外链；另提供基于 ImageMagick 与 cwebp 的预览图生成脚本，以及 Learn 门户的搜索范围配置。目标用户是向该站点提交 PR 的贡献者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hugo 静态站点，./run.sh 本地启动，hugo serve -D 预览草稿
- Markdown + YAML 元数据的内容管理流程，合并到 master 自动部署
- 文档页支持 products/version 标签属性，构建时校验未知产品键
- ImageMagick/cwebp 脚本生成多尺寸文章预览图（jpg/webp）

## 适用场景

- 向 qdrant.tech 提交或修改文章、文档页面
- 为新文章生成社交与卡片预览图
- 在文档页面上标注适用的产品形态与版本

## 场景标签

 · 领域:网站/文档基础设施

## 证据(README 行号)

> L10: - Hugo
> L31: Open http://localhost:1313/ in your browser.

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/landing_page 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-30"]
    y-axis "stars" 61 --> 64
    line [62, 63, 62, 63, 63]
```

2026-10-28 62 → 2026-11-30 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `b8f118a6eb7d` · [字段定义](../../DATASET.md)*
