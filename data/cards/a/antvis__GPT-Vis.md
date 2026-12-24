# antvis/GPT-Vis

⭐ 819 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/antvis/GPT-Vis) · [官网](https://gpt-vis.antv.vision) · 组织维护 · 中文 README

**给 AI agent 和应用把回答渲染成图表的可视化库**

AntV 出品的面向 AI agent 与应用的可视化库：接受 JSON 对象或类 Markdown 的 DSL 语法输入，渲染统计图、关系图与文本可视化，支持流式输出渲染与容错处理不完整数据；内置 28 种分析标注能力（均值、阈值、排名、区间等，由 SDK 计算统计参考），提供 ThemeSpec 可复用主题与 10 个画廊预设；附带 Agent Skill 供 AI 助手获取图表选型与配置指导。基于 G2、G6、T8 构建，以 npm 包形式提供。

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

- 支持 JSON 与 DSL 两种输入格式，DSL 供 LLM 直接生成
- 原生支持模型流式输出渲染，支持部分输入
- 28 种分析标注能力，统计参考由 SDK 计算
- ThemeSpec 主题可跨图表类型复用，附 Theme Studio 与 Agent Skill

## 适用场景

- 在 AI 问答应用中把模型回答实时渲染成图表
- 为 AI agent 添加报表生成与可视化能力
- 在多图表场景统一品牌主题风格

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: An open-source visualization library for AI agents and applications.
> L25: - ✍️ **Markdown-like Syntax** — Simple syntax that LLMs can generate directly, easy to learn and use
> L31: - **Agent Skill** — Give AI assistants guidance for chart selection, configuration, framework integration, and them

## 星数曲线

```mermaid
xychart-beta
    title "antvis/GPT-Vis 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 806 --> 821
    line [807, 808, 809, 811, 814, 815, 816, 817, 818, 819, 820, 819, 819]
```

2026-11-25 807 → 2026-12-24 819（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0f5da96d8507` · [字段定义](../../DATASET.md)*
