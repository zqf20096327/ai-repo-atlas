# conorbronsdon/avoid-ai-writing

⭐ 7,119 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/conorbronsdon/avoid-ai-writing) · [官网](https://chainofthought.show/go/avoid-ai-writing/) · 个人维护

**供 AI agent 调用的写作技能：检测并改写 AI 文风痕迹**

一个面向 agent 框架的技能目录（SKILL.md + references/patterns.md），内置检测引擎按 13 类/59 个 type 识别 AI 写作模式，基于 78 个模式类别与 116 词条的三级替换表工作。支持四种模式：重写（默认）、仅检测、就地编辑（拒绝处理源码/配置/生成数据）、结构审阅。改写只使用草稿已有事实，不发明内容；提供语气画像、语域、受众严格度等选项。仅针对英文校准，其他语言靠独立维护的改编版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测引擎按 P0/P1/P2 严重度标记 13 类 AI 写作模式，对干净改写打 0/100 分
- 78 个模式类别 + 116 词条三级替换表，改写只用草稿已有事实
- 四种模式：重写/仅检测/就地编辑/结构审阅，支持语气画像与受众严格度配置
- 浏览器内可检查草稿，文本不出浏览器

## 适用场景

- 发布博客或社媒帖子前清理 AI 文风痕迹
- 对已有稿件只做检测、按严重度查看问题清单
- 按自己的语气画像或指定语域改写内容
- CI 中对文档做 AI 文风审计

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Audit & rewrite content to remove AI writing patterns. A practical skill for any AI agent. Supports detect-only and 
> L14: A writing skill for Claude Code, Codex, OpenClaw, Hermes, and any other agentskills.io-compatible agent. Give it a 
> L16: 1. **Finds** the patterns that make writing read as AI-generated, graded by severity (P0, P1, P2).

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/avoid-ai-writing 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6380 --> 7186
    line [6447, 6491, 6509, 6531, 6541, 6566, 6587, 6627, 6658, 6677, 6696, 6705, 6733, 6747, 6778, 6797, 6822, 6841, 6856, 6861, 6898, 7023, 7048, 7067, 7073, 7107, 7119]
```

2026-12-02 6,447 → 2026-12-31 7,119（+672）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `bc255fa900bc` · [字段定义](../../DATASET.md)*
