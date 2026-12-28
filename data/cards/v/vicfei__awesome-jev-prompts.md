# vicfei/awesome-jev-prompts

⭐ 19 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/vicfei/awesome-jev-prompts) · 个人维护 · 中文 README

**类型化决策模型的问题设计模式库与引擎选型参考**

面向 Jev 及兼容 /v1/systemone 线格式的类型化决策模型的策展清单：收录 63 条问题模式与反模式（10 个类别，含 Choice/Score/Noul 三原语的模板、阈值与接线指引、已知失败模式），配套引擎选择层（基准地图、场景卡片）、每日刷新的生态排行榜与引擎食谱（五引擎同题对照与可移植性说明）。条目以 CC0 发布，提供中英双语版本。注意：引擎校准不跨引擎迁移，阈值需逐引擎重新拟合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63 条问题模式/反模式，10 类组织，附模板、阈值与失败模式
- 五引擎同题对照（Jev/StartLux/SGLang/Clef/vllm-jev）与可移植性说明
- 基准地图：8+ 个基准的校准/延迟/独立性对比
- 每日刷新的 70 项目 GitHub 生态排行榜

## 适用场景

- 为票据分诊、内容审核等判定型任务选择 Choice/Score/Noul 模式
- 在多个决策引擎之间选择适配自己场景的那个
- 为决策端点设定可靠阈值并做回归测试
- 排查生产环境中 Jev 问题的常见设计错误

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A curated library of question patterns, anti-patterns, and calibration notes for typed decision models — Jev and e
> L112: ## The library — 63 entries in 10 categories

## 星数曲线

```mermaid
xychart-beta
    title "vicfei/awesome-jev-prompts 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-20", "2026-12-28"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-29 15 → 2026-12-28 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `e7c5dee50243` · [字段定义](../../DATASET.md)*
