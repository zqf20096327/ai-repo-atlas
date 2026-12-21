# ErBharatMalhotra/open-source-ai-radar

⭐ 23 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ErBharatMalhotra/open-source-ai-radar) · [官网](https://radar.bharatdn.com) · 个人维护

**面向开发者的开源 AI 仓库评分追踪平台：Impact/Velocity/Health 三轴排名**

一个持续更新的平台，自动发现、分类、评分并追踪 GitHub 上的开源 AI 项目：三层发现管线（topics/关键词/趋势）汇入 SQLite，按 Impact 40%、Velocity 35%、Health 25% 计算雷达分，按星标分四级调度处理频率，输出 Astro 静态网站（9,000+ 项目页）、JSON/CSV API、RSS 与每周报告，全部通过 GitHub Actions 定时运行，每日刷新 6 次。默认用规则分类（AI_PROVIDER=rule），可选 GitHub Models/OpenAI/Ollama 作为分类后端。自托管需 uv 安装并提供 GITHUB_TOKEN。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三轴评分（Impact 40% + Velocity 35% + Health 25%）与历史快照追踪
- 按项目价值分四级（T1-T4）的限流感知调度器，适配 GitHub API 配额
- 异常/爆发检测、趋势解释与每周自动报告（含社交媒体草稿）
- 提供 JSON/CSV API、RSS、SVG 徽章与 llms.txt 数据集指南

## 适用场景

- 我想发现正在崛起但尚未被广泛关注的 AI 开源项目
- 给我的仓库挂上动态雷达分徽章展示评分
- 用 JSON API 或 RSS 把项目趋势数据接入自己的工具流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Open Source AI Radar is a **continuously updated intelligence platform** that discovers, analyzes, scores, and track
> L9: Unlike traditional star-count leaderboards, Radar uses **three-axis scoring** (Impact, Velocity, Health) to find pro
> L74: 1. **Discovery** — Searches GitHub for repos matching 11 AI categories (topics, keywords, trending, free-text name/

## 星数曲线

```mermaid
xychart-beta
    title "ErBharatMalhotra/open-source-ai-radar 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-21"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-22 20 → 2026-12-21 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a33ac7f78eee` · [字段定义](../../DATASET.md)*
