# SE-ML/se-ml.github.io

⭐ 17 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/SE-ML/se-ml.github.io) · [官网](https://se-ml.github.io) · 组织维护

**机器学习软件工程知识站点：实践、模式与文章汇编**

一个知识型网站的源码仓库：`source` 分支存放站点生成器，构建后发布到 GitHub Pages（se-ml.github.io），内容涵盖 ML 软件工程的实践（practices）、模式（patterns）、文章与课程。构建仅需 Python 3、无第三方包，通过 `tools/build.py` 生成页面、旧地址重定向、sitemap 与 robots.txt；内容数据来自旧站抓取（`tools/fetch.py`）及人工编辑的 JSON 文件，旧版 Jekyll 站点已归档到独立分支。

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

- 纯 Python 3 构建站点，无第三方包依赖
- 内容按 practices、patterns、articles、courses 组织
- 自动生成旧地址重定向、sitemap.xml 与 robots.txt
- 旧版站点归档在 `jekyll-2025` 分支并可访问存档页

## 适用场景

- 查阅机器学习软件开发实践与设计模式
- 查找 ML 工程相关文章与课程资料
- 为团队建立 ML 工程规范时参考已整理条目

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: This branch (`source`) holds the generator for https://se-ml.github.io. The built site is on `master`, which GitHub 
> L23: - `content/site.json`: practices, patterns, articles (scraped from the old site by `tools/fetch.py`)

## 星数曲线

```mermaid
xychart-beta
    title "SE-ML/se-ml.github.io 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `07ffd795b6e4` · [字段定义](../../DATASET.md)*
