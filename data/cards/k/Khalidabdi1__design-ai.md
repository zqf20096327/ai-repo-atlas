# Khalidabdi1/design-ai

⭐ 257 · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Khalidabdi1/design-ai) · 个人维护

**供 AI 编码代理生成 UI 用的 DESIGN.md 设计系统文档集合**

从真实公开网站提取 DESIGN.md 文件的策展库，供 AI 编码代理与设计工具读取后生成与目标视觉风格一致的 UI。每份文件按 9 节固定格式编写，覆盖视觉主题、颜色语义角色、排版、组件样式、布局、阴影层级、设计约束、响应式行为与可直接使用的 agent 提示片段。使用方式为从 design-md/ 目录挑选公司文件复制进项目根目录，再让 agent 按该文件生成 UI。覆盖社交、电商、开发者工具、金融、AI 等类别的数百家品牌，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每份 DESIGN.md 遵循固定 9 节格式，含可直接使用的 Agent Prompt Guide 节
- 覆盖 Apple、Stripe、Figma 等多个类别的品牌设计系统文档
- 包含 llms.txt 供 AI 系统解析机器可读摘要
- 通过 GitHub issue 请求新增公司的 DESIGN.md

## 适用场景

- 用 AI 编码代理生成前端时提供具体设计系统参照
- 原型阶段快速套用可识别的设计语言
- 以结构化 markdown 格式研究公开设计系统
- 测试 DESIGN.md 作为可移植 AI 设计约定的效果

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: This repository is a curated library of `DESIGN.md` files extracted from real public websites so AI agents can gener
> L71: |9|Agent Prompt Guide|Ready-to-use prompt snippets and condensed style summary|
> L476: - developers using AI coding agents to generate frontends

## 星数曲线

```mermaid
xychart-beta
    title "Khalidabdi1/design-ai 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-22", "2027-01-02"]
    y-axis "stars" 253 --> 258
    line [254, 255, 257, 257]
```

2026-12-04 254 → 2027-01-02 257（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b437aff5ac5a` · [字段定义](../../DATASET.md)*
