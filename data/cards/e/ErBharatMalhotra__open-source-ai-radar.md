# ErBharatMalhotra/open-source-ai-radar

⭐ 23 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ErBharatMalhotra/open-source-ai-radar) · [官网](https://radar.bharatdn.com) · 个人维护

**给开发者追踪与评分开源 AI 仓库的三轴雷达平台**

持续更新的开源 AI 项目情报平台：通过四层发现机制（topics、关键词、trending、自由文本搜索）抓取 GitHub 上 11,771 个 AI 仓库，存入 SQLite 后按 Impact(40%)/Velocity(35%)/Health(25%) 三轴打分，并做异常与 breakout 检测。GitHub Actions 每日 6 次自动运行流水线，导出 JSON/CSV/RSS、9,000+ 项目页的 Astro 静态网站与 API。分类默认用规则，可经 AI_PROVIDER 环境变量切换到 GitHub Models、OpenAI 或本地 Ollama。安装用 uv sync，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三轴打分（Impact/Velocity/Health）且权重可在 YAML 配置
- 四层发现机制覆盖无 topic 仓库，84% 自动归类到 11 类
- GitHub Actions 自动化：发现 2x/天、处理 4x/天、周报生成
- 提供 JSON/CSV API、RSS、SVG 徽章与 llms.txt 数据指南

## 适用场景

- 我想每周发现正在上升期的开源 AI 项目
- 给我的仓库加一个动态 Radar Score 徽章
- 用 API 程序化拉取仓库评分与分类数据
- 通过周报与社交媒体草稿做内容分发

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Open Source AI Radar is a **continuously updated intelligence platform** that discovers, analyzes, scores, and track
> L18: - **Three-Axis Scoring** — Impact (40%) + Velocity (35%) + Health (25%) with historical tracking
> L229: AI_PROVIDER=rule      # Rule-based only (default, free)

## 星数曲线

```mermaid
xychart-beta
    title "ErBharatMalhotra/open-source-ai-radar 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-27"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-28 20 → 2026-12-27 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5f7e78bbb619` · [字段定义](../../DATASET.md)*
