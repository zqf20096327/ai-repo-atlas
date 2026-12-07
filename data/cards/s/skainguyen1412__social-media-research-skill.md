# skainguyen1412/social-media-research-skill

⭐ 68 · TypeScript · MIT · 推送 2026-02-23 · [GitHub](https://github.com/skainguyen1412/social-media-research-skill) · [官网](https://skainguyen1412.github.io/social-media-research-skill/) · 个人维护

**面向 AI 助手的社媒舆情分析技能：实时抓取 Reddit/X 讨论**

以 npm CLI（sc-research）与 agent 技能形式提供的社交媒体与公众舆论分析工具：抓取 Reddit 与 X 的实时讨论，生成排名、情感、趋势、争议、新兴话题五类结构化 JSON 结果，附本地可视化仪表盘。需至少一个 API key（OPENAI_API_KEY 用于 Reddit，XAI_API_KEY 用于 X），要求 Node.js>=20。可安装为 Claude Code、Cursor、Windsurf 等助手的技能，也可直接用 CLI 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Reddit/X 抓取实时讨论，输出带真实引文的结构化 JSON
- 五类分析：排名/情感/趋势/争议/新兴话题
- sc-research visualize 启动本地交互式仪表盘
- 可安装为 Claude Code/Cursor/Windsurf 等 AI 助手的技能

## 适用场景

- 通过 AI 助手用自然语言做产品口碑与市场趋势调研
- 追踪品牌发布后的公众反应与争议双方论点
- 直接用 CLI 抓取话题数据并生成可视化报告

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L21: **social-media-research-skill** is a social media & public opinion analysis skill for AI agents. It pulls **live di
> L98: - **Works with your AI assistant** — Installs as a skill for Claude, Cursor, Windsurf, and more

## 星数曲线

```mermaid
xychart-beta
    title "skainguyen1412/social-media-research-skill 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 61 --> 69
    line [62, 63, 64, 65, 66, 67, 68, 68]
```

2026-11-07 62 → 2026-12-07 68（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-24 · 置信度 high · 依据 README sha `e9fbd864f4cc` · [字段定义](../../DATASET.md)*
