# TabanAziz/ToTheEdge

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/TabanAziz/ToTheEdge) · 个人维护

**让编程 agent 生成非常规创意的技能，适用于 Claude Code/Codex 等**

一个面向编程 agent 的 Agent Skills 技能，用于生成超出常见答案模式的创意。工作流分七步：固定需求约束、列出模型对普通提问与"要原创"提问的典型答案族并封禁、用脚本随机抽取方向（机制/人物/质感/反转）、写出 12 个候选、按可用性筛选、联网查重并反驳加固、输出创意与最小验证方式。通过插件市场或 npx skills 安装，兼容任何支持 skills 的 agent；创意阶段自动加载，代码、事实、翻译类请求不加载。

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

- 七步创意流程：封禁两类常见答案族后随机抽取方向
- Python 抽取脚本避免模型自选偏置（无 Python 时退化为 shell 随机）
- 基于 mode collapse 相关公开研究（Verbalized Sampling、Artificial Hivemind）
- 16 项任务 576 次对比评测，仅创意类请求触发加载

## 适用场景

- 为游戏设计一个玩家没见过的标志性武器
- 给自己的副业找一个不落俗套的商业点子
- 为乐队构思低成本音乐视频概念

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A skill for coding agents that gets you past the predictable answer.
> L63: The skill loads when you want an idea, a story, a song, a design, a game, a product or an event. It stays out of co

## 星数曲线

```mermaid
xychart-beta
    title "TabanAziz/ToTheEdge 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `aed2f2b397ac` · [字段定义](../../DATASET.md)*
