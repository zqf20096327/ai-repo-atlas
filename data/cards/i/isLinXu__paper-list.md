# isLinXu/paper-list

⭐ 175 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护

**每日自动追踪并分类 arXiv 论文的清单站点**

一个自动化的 arXiv 论文追踪系统：GitHub Actions 每 8 小时调用 Papers with Code API 拉取论文，补充 arXiv 链接、翻译链接与代码仓库链接，按 20+ 个计算机视觉与 AI 主题生成 Markdown 列表，同时输出到 GitHub README 和 Jekyll 驱动的 GitHub Pages。附带趋势图表、主题排名、作者排名、开源代码覆盖率等分析面板，提供 `?view=agent` 紧凑阅读模式与 `config.yaml` 自定义关键词过滤，可按月归档浏览。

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

- GitHub Actions 每 8 小时自动拉取、分类论文，无需人工干预
- 覆盖 20+ 个 CV/AI 主题并按月归档
- 自动附加 arXiv PDF、翻译、讨论与代码链接
- 提供趋势图表、主题排名与代码覆盖率分析面板

## 适用场景

- 按主题每日浏览最新的计算机视觉与 AI 论文
- 为特定研究方向配置关键词过滤自动追踪
- 查看某领域的活跃作者与开源代码覆盖率趋势

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates
> L17: Every day, GitHub Actions automatically polls the Papers with Code API, enriches paper metadata with arXiv links, t

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16"]
    y-axis "stars" 169 --> 176
    line [170, 171, 172, 173, 174, 175, 175]
```

2026-11-17 170 → 2026-12-16 175（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cb3267fff28c` · [字段定义](../../DATASET.md)*
