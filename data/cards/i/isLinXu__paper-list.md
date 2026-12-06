# isLinXu/paper-list

⭐ 172 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护 · 中文 README

**按主题自动追踪整理 arXiv 论文的每日更新清单**

基于 GitHub Actions 每 8 小时自动运行的 arXiv 论文追踪系统：轮询 Papers with Code API，为论文补充 arXiv 链接、翻译链接与代码仓库链接，按 24 个计算机视觉与 AI 主题生成 Markdown 清单，同时输出 GitHub README 与 Jekyll 静态站点。提供关键词配置（config.yaml）、趋势图表、主题排名、作者排行等分析面板，以及面向 agent 的紧凑阅读视图。需 Python 3.10+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 每 8 小时自动抓取并分类 20+ 研究主题的论文
- 自动附加 arXiv PDF、翻译、阅读、alphaXiv 讨论与代码链接
- 提供趋势图表、主题排名、作者排行与代码覆盖率分析面板
- GitHub Pages 支持 ?view=agent 紧凑阅读模式，关键词可经 config.yaml 自定义

## 适用场景

- 按主题浏览计算机视觉与 AI 领域的最新论文更新
- 查看各研究方向的活跃度趋势与高产出作者
- Fork 后定制关键词过滤，建立自己的论文追踪清单

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates
> L17: Every day, GitHub Actions automatically polls the Papers with Code API, enriches paper metadata with arXiv links, t

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-27", "2026-11-28", "2026-12-06"]
    y-axis "stars" 165 --> 173
    line [166, 170, 171, 172, 172]
```

2026-11-06 166 → 2026-12-06 172（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3fd694785c8c` · [字段定义](../../DATASET.md)*
