# isLinXu/paper-list

⭐ 175 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护

**每日自动追踪并分类 arXiv 论文的清单站，供研究者查阅**

自动化 arXiv 论文追踪系统：GitHub Actions 每 8 小时轮询 Papers with Code API，抓取 20+ 个计算机视觉与 AI 主题的最新论文，补充 arXiv 链接、翻译服务与代码仓库链接，生成 GitHub README 与 GitHub Pages 两种 Markdown 输出。附带趋势图表、主题排名、作者统计与代码覆盖率的分析面板，支持 config.yaml 自定义检索关键词与 ?view=agent 紧凑阅读模式。用户需 Python 3.10+，可 clone 后自行运行或 fork 定制。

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

- GitHub Actions 每 8 小时自动抓取与分类，覆盖 22 个研究主题
- 自动附加 arXiv PDF、翻译、alphaXiv 讨论与代码仓库链接
- 研究洞察面板：每日趋势、主题排名、高产作者、开源代码覆盖率
- config.yaml 可配置检索关键词，支持 --dry-run 预览与按主题抓取

## 适用场景

- 按主题浏览最新的计算机视觉与 AI 论文
- 为特定研究方向配置关键词自动追踪文献
- 查看某领域的月度存档与研究趋势统计

## 场景标签

`科研工具` `精选清单` · 领域:学习与行业

## 证据(README 行号)

> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates
> L17: Every day, GitHub Actions automatically polls the Papers with Code API, enriches paper metadata with arXiv links, t

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-20"]
    y-axis "stars" 169 --> 176
    line [170, 171, 172, 173, 174, 175, 175]
```

2026-11-21 170 → 2026-12-20 175（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `67e7c086976e` · [字段定义](../../DATASET.md)*
