# isLinXu/paper-list

⭐ 172 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护 · 中文 README

**自动追踪并按主题整理 arXiv 最新论文的每日更新清单**

基于 GitHub Actions 每 8 小时自动运行的 arXiv 论文追踪系统：从 Papers with Code API 拉取论文，补充 arXiv 链接、翻译入口与代码仓库链接，按 20+ 计算机视觉与 AI 主题（检测、分割、扩散模型、LLM、具身智能等）分类，生成 README 与 GitHub Pages 双格式输出。附带趋势图表、主题排名、作者排名与代码覆盖率的分析面板；搜索关键词可通过 config.yaml 自定义，支持 fork 后自建流水线。Apache-2.0 许可。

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

- GitHub Actions 每 8 小时自动抓取并分类论文，无需人工干预
- 20+ CV/AI 主题分类与按月归档浏览
- 自动附加 arXiv PDF、翻译、alphaXiv 讨论与代码链接
- 趋势图表、主题排名、Top 作者与代码覆盖率分析面板

## 适用场景

- 每日追踪计算机视觉与 AI 各方向的最新 arXiv 论文
- 按主题月度归档回顾某领域研究进展
- 查看某领域的高产作者与开源代码覆盖情况

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates
> L17: Every day, GitHub Actions automatically polls the Papers with Code API, enriches paper metadata with arXiv links, t

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-27", "2026-11-28", "2026-12-07"]
    y-axis "stars" 165 --> 173
    line [166, 170, 171, 172, 172]
```

2026-11-07 166 → 2026-12-07 172（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `dbb649083f4c` · [字段定义](../../DATASET.md)*
