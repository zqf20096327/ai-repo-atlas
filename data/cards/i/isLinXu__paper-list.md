# isLinXu/paper-list

⭐ 172 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护

**每日自动抓取并按 20+ 主题归类 arXiv 论文的追踪清单**

由 GitHub Actions 每 8 小时自动运行的 arXiv 论文追踪系统：调用 Papers with Code API 抓取最新论文，补充 arXiv PDF、翻译、代码仓库、alphaXiv 讨论等链接，按 20+ 计算机视觉与 AI 主题分类，生成 Markdown 清单并同时输出到 GitHub README 与 Jekyll GitHub Pages。提供趋势图表、主题排名、高产作者、代码覆盖率等分析看板，以及面向 agent 的紧凑阅读模式（?view=agent）。关键词过滤通过 config.yaml 自定义，Python 3.10+ 运行，Apache 2.0 许可。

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

- GitHub Actions 每 8 小时自动抓取与归类，无需人工干预
- 20+ 研究主题分类与按月归档浏览
- 自动附加 arXiv PDF、翻译、代码仓库、alphaXiv 讨论链接
- 趋势图表、主题排名、作者排行与代码覆盖率分析看板

## 适用场景

- 每日跟踪计算机视觉与 AI 各方向的最新论文
- 按主题浏览历史论文月度归档
- 查看研究趋势与开源代码覆盖率等分析数据
- 通过 agent 阅读模式获取紧凑的论文清单

## 场景标签

`精选清单` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates
> L17: Every day, GitHub Actions automatically polls the Papers with Code API, enriches paper metadata with arXiv links, t

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-27", "2026-11-28", "2026-12-01"]
    y-axis "stars" 165 --> 173
    line [167, 168, 166, 170, 171, 172, 172]
```

2026-10-29 167 → 2026-12-01 172（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `aacb61daebb6` · [字段定义](../../DATASET.md)*
