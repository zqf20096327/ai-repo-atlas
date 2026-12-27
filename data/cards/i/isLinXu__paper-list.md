# isLinXu/paper-list

⭐ 176 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护

**每日自动追踪并分类 arXiv 论文的清单（20+ 主题）**

由 GitHub Actions 每 8 小时自动运行的 arXiv 论文追踪系统：从 Papers with Code API 拉取最新论文，按 20+ 计算机视觉与 AI 主题分类，补充 arXiv 链接、翻译链接与代码仓库链接，生成 Markdown 清单并同时输出到 GitHub README 与 GitHub Pages 网站。提供关键词自定义（config.yaml）、月度归档、趋势图表与作者排名等分析页，以及面向 agent 的紧凑阅读模式。需 Python 3.10+，通过 git clone 获取并运行脚本。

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

- GitHub Actions 每 8 小时自动抓取、分类并生成清单，无人工干预
- 覆盖 20+ CV/AI 研究主题，按研究赛道与月度归档组织
- 自动附加 arXiv PDF、翻译、alphaXiv 讨论与代码仓库链接
- 提供研究趋势图表、主题排名、高产作者与代码覆盖率分析页

## 适用场景

- 每天快速浏览某个 CV/AI 研究方向的最新 arXiv 论文
- 按月份回溯某主题的历史论文列表
- 查看某领域的发文趋势与开源代码覆盖率

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates
> L17: Every day, GitHub Actions automatically polls the Papers with Code API, enriches paper metadata with arXiv links, t

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-27"]
    y-axis "stars" 171 --> 177
    line [172, 173, 174, 175, 176]
```

2026-11-28 172 → 2026-12-27 176（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `562fea907700` · [字段定义](../../DATASET.md)*
