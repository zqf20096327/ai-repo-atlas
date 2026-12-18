# isLinXu/paper-list

⭐ 175 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护

**为科研者自动追踪并分类每日 arXiv 新论文的清单**

通过 GitHub Actions 每 8 小时轮询 Papers with Code API，抓取并按 20+ 计算机视觉与 AI 主题分类整理最新论文；自动补充 arXiv PDF、翻译、代码仓库与 alphaXiv 讨论链接，生成 GitHub README 与 Jekyll GitHub Pages 双端 Markdown 页面。提供趋势图、主题排名、高产出作者等分析看板，关键词过滤经 config.yaml 配置，并支持 `?view=agent` 紧凑阅读模式。需 Python 3.10+，Apache 2.0 许可。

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

- GitHub Actions 每 8 小时自动抓取与更新，无需人工干预
- 20+ 主题分类与按月归档组织论文
- 自动附加 arXiv PDF、翻译、代码仓库、alphaXiv 讨论链接
- 趋势图表、主题排名、作者排行与代码覆盖率分析

## 适用场景

- 每天浏览 CV/AI 各方向最新论文与开源代码
- 按主题或月份归档查找历史文献
- 通过 config.yaml 自定义关注的关键词主题

## 场景标签

`科研工具` `精选清单` · 领域:学习与行业

## 证据(README 行号)

> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates
> L17: Every day, GitHub Actions automatically polls the Papers with Code API, enriches paper metadata with arXiv links, t
> L41: |🤖 **Dual Reading Modes**|Human-facing view + compact `?view=agent` mode|

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 169 --> 176
    line [170, 171, 172, 173, 174, 175, 175]
```

2026-11-19 170 → 2026-12-18 175（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `26d66a3f20a4` · [字段定义](../../DATASET.md)*
