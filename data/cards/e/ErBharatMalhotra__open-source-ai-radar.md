# ErBharatMalhotra/open-source-ai-radar

⭐ 23 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ErBharatMalhotra/open-source-ai-radar) · [官网](https://radar.bharatdn.com) · 个人维护

**追踪并评分 11,700+ 开源 AI 仓库的趋势雷达**

持续更新的开源 AI 项目追踪平台：通过 GitHub API 按话题、关键词、趋势活动与自由文本四层发现仓库，存入 SQLite 后按 Impact(40%)/Velocity(35%)/Health(25%) 三轴打分并保留历史快照。提供 Astro 静态网站（9,000+ 项目页、排名、对比、周报）、JSON/CSV API、RSS 与 README 徽章；流水线经 GitHub Actions 每日 6 次自动运行，受分层调度与限流预算约束。本地可用 uv 安装并经 CLI 运行各阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三轴评分（Impact/Velocity/Health）权重可在 YAML 中配置
- 四层发现机制覆盖未打 topic 的仓库，11 个 AI 类别自动分类
- 分层调度与限流感知，适配 GitHub 1,000 GraphQL points/小时预算
- 输出 JSON/CSV/RSS/API 与 llms.txt 数据接口

## 适用场景

- 发现正在获得关注的开源 AI 项目
- 对比多个 AI 仓库的 Impact/Velocity/Health 得分
- 给自己的开源项目挂动态评分徽章
- 程序化获取追踪仓库数据用于分析

## 场景标签

 · 领域:开源生态分析/开发者工具

## 证据(README 行号)

> L7: Open Source AI Radar is a **continuously updated intelligence platform** that discovers, analyzes, scores, and track
> L18: - **Three-Axis Scoring** — Impact (40%) + Velocity (35%) + Health (25%) with historical tracking
> L78: 5. **Scoring** — Computes Impact/Velocity/Health scores and Radar Score

## 星数曲线

```mermaid
xychart-beta
    title "ErBharatMalhotra/open-source-ai-radar 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-26"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-27 20 → 2026-12-26 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `87e9c7c62d52` · [字段定义](../../DATASET.md)*
