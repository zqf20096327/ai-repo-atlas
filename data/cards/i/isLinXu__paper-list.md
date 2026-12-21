# isLinXu/paper-list

⭐ 175 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护 · 中文 README

**面向研究者的每日自动更新的 arXiv 论文分类清单**

自动化 arXiv 论文追踪系统：通过 GitHub Actions 每 8 小时轮询 Papers with Code API，获取论文元数据并附加 arXiv PDF、翻译、代码仓库与 alphaXiv 讨论链接，按 20+ 个计算机视觉与 AI 主题分类组织，生成 GitHub README 与 Jekyll GitHub Pages 两种输出。提供趋势图表、主题排名、高产作者与代码覆盖率分析面板；关键词搜索过滤器可通过 config.yaml 自定义。需 Python 3.10+，通过 git clone 获取源码运行。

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

- GitHub Actions 每 8 小时自动抓取与分类，无需人工干预
- 20+ 主题分类覆盖 CV/AI，按月归档组织
- 自动附加 arXiv PDF、翻译、代码与讨论链接
- 提供 `?view=agent` 紧凑阅读模式与研究洞察仪表盘

## 适用场景

- 按主题浏览最新 CV/AI 论文，跟踪研究动向
- 为特定研究方向配置关键词过滤器自动追踪论文
- 查看主题排名、每日趋势与开源代码覆盖率

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates
> L17: Every day, GitHub Actions automatically polls the Papers with Code API, enriches paper metadata with arXiv links, t
> L36: |🔄 **Daily Auto-Update**|Runs every 8 hours via GitHub Actions — zero manual intervention|

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21"]
    y-axis "stars" 169 --> 176
    line [170, 171, 172, 173, 174, 175, 175]
```

2026-11-22 170 → 2026-12-21 175（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8274cb519045` · [字段定义](../../DATASET.md)*
