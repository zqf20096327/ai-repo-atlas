# isLinXu/paper-list

⭐ 175 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护 · 中文 README

**面向研究者的 arXiv 论文每日自动追踪清单**

自动化 arXiv 论文追踪系统：GitHub Actions 每 8 小时轮询 Papers with Code API，补充 arXiv 链接、翻译链接与代码仓库链接，按 20+ 个计算机视觉与 AI 主题分类生成 Markdown 列表，输出到 GitHub README 与 Jekyll GitHub Pages 两种形式。支持 config.yaml 自定义检索关键词、月度归档、趋势/主题排名/作者/代码覆盖率分析面板，并提供面向 agent 的紧凑阅读模式。需 Python 3.10+，通过 git clone 获取后运行脚本。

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

- GitHub Actions 每 8 小时自动抓取并分类 20+ 主题的 arXiv 论文
- 自动附上 arXiv PDF、翻译、阅读、alphaXiv 讨论与代码链接
- 研究洞察面板：趋势图、主题排名、高产作者、代码覆盖率
- ?view=agent 面向 agent 的紧凑低噪阅读模式

## 适用场景

- 按主题浏览计算机视觉与 AI 最新论文
- 为研究组追踪特定方向的论文动态
- 查看某领域的活跃度趋势与开源代码覆盖情况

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
    x-axis ["2026-11-24", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-23"]
    y-axis "stars" 169 --> 176
    line [170, 171, 172, 173, 174, 175, 175]
```

2026-11-24 170 → 2026-12-23 175（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d1e5b760da5c` · [字段定义](../../DATASET.md)*
