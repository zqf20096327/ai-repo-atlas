# HaoyunT/Embodied-daily

⭐ 44 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/HaoyunT/Embodied-daily) · 个人维护

**每日精选具身智能 arXiv 论文的 AI 日报工具**

每天从 arXiv 拉取具身智能新论文（VLA、机器人操作、灵巧手、人形、导航、世界模型、sim-to-real 等），多查询合并去重后交由 Claude 按重要性排序并选出 Top 10，为每篇生成 TL;DR、文献定位、问题/方法/新颖性/结果/局限的结构化摘要。通过 Bark 推送到 iPhone、macOS 通知与邮件投递，并保留可搜索的 Markdown 存档。可跑在 GitHub Actions 或本地 launchd 定时运行；无 API key 时回退为原始摘要加关键词标签。单个 Python 文件，仅用标准库加系统 curl。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude 按兴趣偏好排序并撰写每篇论文的结构化摘要
- Bark iPhone 推送、macOS 通知、邮件与 Markdown 存档四种投递
- 支持 GitHub Actions 云端定时运行与 launchd 本地调度
- 无 API key 时回退输出原始摘要与关键词标签

## 适用场景

- 每天在手机上收到具身智能新论文的精选摘要
- 按自己的研究兴趣定制论文排序
- fork 仓库后云端定时运行，无需本机开机

## 场景标签

`科研工具` `多模态` · 领域:学习与行业

## 证据(README 行号)

> L19: Every morning at 09:30, embodied-daily pulls the newest **Embodied AI** papers from arXiv (VLA, robot manipulation,
> L26: |🧠 **AI curation**|Claude ranks the candidates by importance (biased towards your `interests`) and writes for each 
> L58: 2. **AI ranking (by importance + relevance).** Titles and abstracts are sent to Claude, which selects the `top_n` (

## 星数曲线

```mermaid
xychart-beta
    title "HaoyunT/Embodied-daily 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 11 --> 54
    line [14, 21, 30, 39, 48, 51, 45, 44, 44]
```

2026-11-29 14 → 2026-12-24 44（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ba01bcde925f` · [字段定义](../../DATASET.md)*
