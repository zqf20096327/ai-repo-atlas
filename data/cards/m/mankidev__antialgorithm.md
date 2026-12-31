# mankidev/antialgorithm

⭐ 2,695 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mankidev/antialgorithm) · 个人维护 · 中文 README

**面向 agent 的创意技能：让模型远离最初最平庸的选择**

一个加载到 agent（Claude Code、Codex、Cursor、OpenCode 等）中的技能，作用于命名、故事、游戏点子、海报、UI 等创意任务：促使模型先说出其最初的、最平均的选项，再基于项目语境给出理由地离开该选项。附带四个 Python 脚本：seed.py 以系统随机性生成视觉/文本/点子起点并记录历史避免重复，moves.py 记录非常规答案的主要手法供后续参考，rough.py 扰动 SVG 直线与间距以呈现手工感，check.py 渲染 SVG 并列出文字溢出、遮挡、低对比等问题。脚本需 Python 3，check.py 另需 numpy、Pillow 与 rsvg-convert 或 cairosvg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 促使模型离开首个最平均选项并给出基于项目的理由
- seed.py 基于系统随机性生成种子，跨会话记录历史避免重复
- rough.py 对 SVG 做手工感扰动，check.py 检查文字溢出/遮挡/对比度
- 可将 SKILL.md 的 description 改写为 opt-in 模式，仅在点名时加载

## 适用场景

- 给游戏或产品起名时避免第一反应的普通选项
- 生成海报 SVG 时引入更不落俗套的视觉方案
- 检查生成的 SVG 文字是否溢出边缘或对比度过低

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: Agent skill for creative work: names, story, game ideas, posters, UI. It makes the model name its first, most avera
> L21: The skills CLI puts it where your agent reads skills, for Codex, Cursor, OpenCode, Claude Code and others:

## 星数曲线

```mermaid
xychart-beta
    title "mankidev/antialgorithm 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 902 --> 2858
    line [1065, 1129, 1177, 1230, 1248, 1278, 1301, 1333, 1344, 1355, 1363, 1377, 1422, 1489, 1584, 1754, 1884, 1981, 2084, 2148, 2205, 2251, 2294, 2393, 2481, 2642, 2695]
```

2026-12-02 1,065 → 2026-12-31 2,695（+1,630）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a7b19ca43cd3` · [字段定义](../../DATASET.md)*
