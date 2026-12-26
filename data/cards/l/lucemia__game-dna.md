# lucemia/game-dna

⭐ 65 · HTML · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lucemia/game-dna) · [官网](https://game-dna.pages.dev) · 个人维护 · 中文 README

**给编码 agent 用的 100+ 浏览器游戏元素库：模块+提示词+可玩 demo**

以编码 agent 技能（skill）形式分发的浏览器游戏元素合集，覆盖战斗系统、特效手感、UI 文本、地图移动等类别。每个元素包含三件东西：一个无依赖的 MIT JavaScript 模块、一段不超过 600 词的接入提示词（写明挂接点、禁改范围与常见错误）、以及无需浏览器的自检与可见的验收检查；多数元素附带可玩 demo。支持多元素组合：站内 Basket 校验兼容性并生成合并提示词与模块 zip。通过 npx skills 命令安装为 Claude Code、Codex、Cursor 等编码 agent 的技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100+ 游戏元素，每条含 JS 模块、≤600 词提示词与自检/验收检查
- 以 agent 技能安装（npx skills），适配 Claude Code、Codex、Cursor 等
- Basket 组合多个元素时校验兼容性并生成合并提示词与模块 zip
- 每元素附可玩 demo，部分 demo 使用 AI 生成美术

## 适用场景

- 给自己的浏览器游戏让 agent 一句话加入伤害数字、打击停顿等效果
- 游戏开发前浏览元素 demo，挑选需要的手感与系统素材
- 用 Basket 一次给 agent 交付多个互相兼容的元素

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **100+ game elements for your coding agent. Pick one, bring your browser game, and the agent wires it into your code
> L12: **Install it as a skill** (Claude Code, Codex, Cursor and most other coding agents):
> L50: Game DNA gives the agent three things instead of a guess:

## 星数曲线

```mermaid
xychart-beta
    title "lucemia/game-dna 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 71
    line [5, 9, 10, 11, 12, 14, 15, 27, 31, 56, 60, 61, 63, 64, 65, 65]
```

2026-11-27 5 → 2026-12-26 65（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6002f5b0295c` · [字段定义](../../DATASET.md)*
