# x-haose/x-iztro

⭐ 10 · Rust · MIT · 推送 2026-11-26 · [GitHub](https://github.com/x-haose/x-iztro) · [官网](https://ziwei.x-haose.com/) · 个人维护 · 中文 README

**紫微斗数排盘引擎，输出可交 LLM 解读的结构化命盘**

以 Rust 为核心、提供 Python/Go/JS·TS 绑定的紫微斗数排盘库：输入出生日期与时辰，确定性地生成十二宫、约 100 颗星曜（含亮度与四化）、六个大限层级与 64 条格局判定的结构化命盘，并可渲染为多语言文本或 JSON。内置可替换的中文知识包（162 星曜、64 格局解读文本），支持八字反查与命盘特征反推出生日期，提供 to_text 输出与 MCP 服务器以对接 LLM 流水线。计算逻辑逐字段对齐 JavaScript iztro，以 747,572 个黄金用例做回归校验。适合需要程序化排盘并接入 AI 解读的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 核心 + Python/Go/JS·TS 四语言绑定，同一数据各语言结果一致
- 64 条格局判定与可替换的解读知识包（默认中文，可作 RAG 语料）
- 八字四柱反查与命盘特征反推出生日期（剪枝枚举 + 全量复排验证）
- 747,572 个黄金用例与 iztro 逐字段零容差比对

## 适用场景

- 为 AI 命理解读应用提供确定性排盘数据
- 通过 MCP 服务器在 AI 客户端中直接排盘
- 按八字或命盘特征反查候选出生日期
- 跨语言后端共享同一套排盘结果

## 场景标签

 · 领域:传统文化/命理排盘工具

## 证据(README 行号)

> L18: x-iztro is a Zi Wei Dou Shu (紫微斗数, Chinese "Purple Star" astrology) chart
> L24: text an LLM can read.
> L26: > Casting a chart is arithmetic, not interpretation. A language model gets some
> L29: > hands the model the part it is actually good at: **reading** the chart.
> L240: replaced with an overlay pack. It doubles as a ready-made RAG

## 星数曲线

```mermaid
xychart-beta
    title "x-haose/x-iztro 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-06"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-06 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f660a7814a96` · [字段定义](../../DATASET.md)*
