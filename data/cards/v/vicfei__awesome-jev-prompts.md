# vicfei/awesome-jev-prompts

⭐ 19 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/vicfei/awesome-jev-prompts) · 个人维护 · 中文 README

**类型化决策模型（Jev）的问题设计模式清单与引擎选型指南**

面向类型化决策模型（Jev 及 System One 兼容引擎）的策展清单：收录 63 条问题模式与反模式，分 10 个类别（Choice/Score/Noul 模式、路由分诊、护栏验证、上下文压缩、校准评估等），每条含问题模板、阈值接线指引与失败模式。配套引擎选型层（基准图谱 + 场景卡片）与每日刷新的生态排行榜。README 给出 Python/TypeScript SDK 快速开始，提供中英双语版本，采用 CC0 许可。使用前提是具备可访问的类型化决策引擎端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63 条问题模式分 10 类，含反模式与校准说明
- 五引擎同一问题集的可移植性对照（Jev/StartLux/SGLang/Clef/vllm-jev）
- 基准图谱与每日刷新的生态排行榜（70 个 GitHub 项目）
- 中英双语，CC0 许可

## 适用场景

- 为意图路由、工具选择等判断型任务查找可复用的问题模式
- 在多个决策引擎间迁移问题集时校准阈值
- 为生产系统设计护栏与验证类判断问题

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A curated library of question patterns, anti-patterns, and calibration notes for typed decision models — Jev and e
> L112: ## The library — 63 entries in 10 categories
> L156: The patterns above tell you *how to ask*; these tell you *which engine to ask*. No engine wins every scenario — si

## 星数曲线

```mermaid
xychart-beta
    title "vicfei/awesome-jev-prompts 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-20", "2026-12-23"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-24 15 → 2026-12-23 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `752fb66aabd9` · [字段定义](../../DATASET.md)*
