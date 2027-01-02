# Khalidabdi1/design-ai

⭐ 257 · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Khalidabdi1/design-ai) · 个人维护

**供 AI agent 生成 UI 用的 DESIGN.md 设计系统文件库**

从公开网站提取的 DESIGN.md 文件集合，按社交、电商、开发者工具、金融、AI 等类别收录 Apple、Stripe、Figma 等品牌条目。每个文件遵循 9 段固定格式（视觉主题、色板语义角色、排版、组件样式、布局、阴影层级、风格约束、响应式、Agent 提示指南），供 AI coding/design agent 读取后生成与目标设计系统一致的界面。使用方式为选取文件复制到项目根目录并在提示中引用，附 llms.txt 机器可读摘要，MIT 许可。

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

- DESIGN.md 文件遵循统一 9 段格式（色板/排版/组件/布局/响应式等）
- 按社交、电商、开发者工具、金融、AI 等类别组织多品牌条目
- 每份文件含 Agent Prompt Guide 与风格摘要提示片段
- 附 llms.txt 供 AI 系统解析项目摘要

## 适用场景

- 给 AI coding agent 提供设计系统参照以生成前端界面
- 为快速原型选定一个可识别的设计语言
- 以结构化 markdown 形式研究公开网站的设计系统

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: This repository is a curated library of `DESIGN.md` files extracted from real public websites so AI agents can gener
> L59: Every file follows a consistent 9-section format:
> L470: - developers using AI coding agents to generate frontends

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b695237f8a06` · [字段定义](../../DATASET.md)*
