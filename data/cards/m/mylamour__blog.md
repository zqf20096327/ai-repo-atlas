# mylamour/blog

⭐ 65 · JavaScript · 推送 2026-11-23 · [GitHub](https://github.com/mylamour/blog) · [官网](https://fz.cool) · 个人维护 · 中文 README

**个人双语技术博客（Hexo 静态站，安全/机器学习主题）**

基于 Hexo 的个人博客站点仓库，托管于 Netlify，中英双域名（fz.cool 与 iami.xyz）发布，内容涉及机器学习、安全架构等主题。仓库包含主题定制、字体子集化与构建时压缩等性能配置、SEO 与 hreflang 双语互链、Mermaid 渲染、giscus 评论系统，以及可选的本地 pre-commit 检查（校验中英文章配对与 translated 标记）。README 记录了 2014 年至今的站点迁移与功能变更日志。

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

- Hexo 静态站点，Netlify 双站点部署（HEXO_CONFIG 环境变量驱动）
- 中英双语发布与自动配对校验（hreflang、canonical、站点级 alternates）
- 性能配置：字体子集化 woff2、构建时压缩、图片懒加载、缓存头
- 可选本地 pre-commit 钩子校验中英文章互译完整性

## 适用场景

- 浏览作者关于机器学习与安全架构的文章
- 参考 Hexo 双语博客的部署与性能优化配置
- 查看作者的书、阅读列表与笔记入口

## 场景标签

 · 领域:个人博客/内容站点

## 证据(README 行号)

> L1: > Good morning, and in case I don't see ya, good afternoon, good evening, and good night
> L40: * Launch English edition at https://iami.xyz (single repo + `_config.en.yml` + second Netlify site, `HEXO_CONFIG` e

## 星数曲线

```mermaid
xychart-beta
    title "mylamour/blog 星数(近 3 点)"
    x-axis ["2026-10-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-10-28 64 → 2026-11-30 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-24 · 置信度 low · 依据 README sha `2ea696bd6067` · [字段定义](../../DATASET.md)*
