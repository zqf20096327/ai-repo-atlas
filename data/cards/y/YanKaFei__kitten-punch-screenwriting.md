# YanKaFei/kitten-punch-screenwriting

⭐ 14 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/YanKaFei/kitten-punch-screenwriting) · 个人维护 · 中文 README

**中文编剧 Agent Skill：剧本开发、续写与证据式诊断**

以 SKILL.md 形式分发的标准 Skill 包，供 Claude Code / DeepSeek Harness 等 Agent 加载，用于中文剧本的从零开发、续写、改戏、对白打磨、结构诊断与长篇连续性维护。内置主角驱动因果、场景价值转折、故事状态机、人物知识边界、承诺-兑现追踪、14 道逐项给证据的 QC、单调修复与按 Sequence/集滚动更新的长篇记忆快照。覆盖概念超短片到电影长片、剧集与竖屏微短剧五种形态。边界声明：判断由人做，QC 给证据而非判决，不含版权素材。MIT 许可，附校验脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 故事状态机：人物图谱、关系、承诺-兑现等唯一真实来源维护
- 14 道证据式 QC：逐项给证据而非打分
- 长篇记忆快照保障多集连续性
- 支持 Claude Code / DeepSeek Harness 等平台加载

## 适用场景

- 从零开发长片或剧集剧本并维护跨集连续性
- 对已有剧本做剧本医生式结构与因果诊断
- 打磨中文对白的自然度与潜台词
- 竖屏微短剧的每集卡点与承诺-兑现设计

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L22: Kitten Punch Screenwriting 是一个面向中文编剧工作的 Agent Skill：从零开发、续写、改戏、对白打磨、剧本医生、结构诊断与长篇连续性维护。
> L24: 它内置一套“因果优先、证据循环”的工程化写作方法。它不是提示词合集，而是一台把**故事状态**当作账本维护的编译器：每个场景都是一次状态事务，只有通过 QC 才允许提交，失败不会污染整个故事。
> L58: 这是一个标准 Skill 包，可作为 Claude Code / DeepSeek Harness 等 Agent 的技能加载：把本目录放进对应平台的 `skills/` 目录，或直接让 Agent 读取 `SKILL.md` 作

## 星数曲线

```mermaid
xychart-beta
    title "YanKaFei/kitten-punch-screenwriting 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-03 10 → 2026-12-23 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5fc0f8583960` · [字段定义](../../DATASET.md)*
