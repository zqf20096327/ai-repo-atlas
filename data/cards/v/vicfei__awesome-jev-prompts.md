# vicfei/awesome-jev-prompts

⭐ 19 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/vicfei/awesome-jev-prompts) · 个人维护 · 中文 README

**typed 决策模型的问题模式库：63 条模式与引擎选型追踪**

面向 Jev 及兼容 System One 格式引擎的策展清单：收录 63 条问题模式/反模式（10 个类别，含模板、阈值接线、失败模式与来源），配套引擎选择层（benchmark 地图 + 场景卡）、引擎 cookbook、每日刷新的生态排行榜与 linter。同一问题集可在 Jev、StartLux、SGLang、Clef、vllm-jev 等引擎间复用，附可移植性差异说明与校准漂移提示。提供 Python/TypeScript 快速上手示例，含中文版全部 51 条译本。License 为 CC0。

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

- 63 条问题模式按 10 类组织，每条含模板、阈值指引、失败模式与来源
- 同一问题集在 5 个引擎（Jev/StartLux/SGLang/Clef/vllm-jev）上可移植运行
- benchmark 地图 + 场景卡构成引擎选型层，排行榜每日刷新
- 确定性输出机制说明：一次前向读出分布，无解码采样

## 适用场景

- 给 typed 决策模型找可复用的问题模板与反模式
- 按任务场景选择决策模型引擎并对比 benchmark
- 为生产系统做阈值校准与问题设计的回归测试

## 场景标签

`提示工程` `精选清单` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Awesome Jev Prompts
> L3: > A curated library of question patterns, anti-patterns, and calibration notes for typed decision models — Jev and e
> L112: ## The library — 63 entries in 10 categories

## 星数曲线

```mermaid
xychart-beta
    title "vicfei/awesome-jev-prompts 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-20", "2026-12-27"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-28 15 → 2026-12-27 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `33f4c0667ea0` · [字段定义](../../DATASET.md)*
