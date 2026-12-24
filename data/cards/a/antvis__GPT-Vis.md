# antvis/GPT-Vis

⭐ 819 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/antvis/GPT-Vis) · [官网](https://gpt-vis.antv.vision) · 组织维护 · 中文 README

**为 AI agent 与应用把模型输出渲染成图表的可视化库**

AntV 出品的开源可视化库：接受 JSON 对象或类 Markdown 的 DSL 语法输入，渲染统计图表、关系图与文本可视化，并提供 28 种分析标注（均值、阈值、排名、区间等，统计参考值由 SDK 计算）。输入支持流式部分渲染，可容错处理不完整或畸形的 AI 生成内容；主题以 ThemeSpec 形式跨图表复用。面向为 AI agent 和应用开发图表能力的前端开发者，另提供 Agent Skill 指导 AI 助手选图与配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 与类 Markdown DSL 双输入格式，DSL 可由 LLM 直接生成
- 支持流式部分输入渲染，容错不完整或畸形数据
- 28 种分析标注能力，统计参考值由 SDK 计算
- 基于 G2/G6/T8，兼容 vanilla JS、React、Vue 等框架

## 适用场景

- 在 AI 对话应用中把模型回答实时渲染为图表
- 为 agent 配置图表选择与配置的技能指引
- 统计报表、网络关系图与表格/摘要的统一主题输出

## 场景标签

 · 领域:前端可视化/AI 应用开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c69afbd4a0b5` · [字段定义](../../DATASET.md)*
