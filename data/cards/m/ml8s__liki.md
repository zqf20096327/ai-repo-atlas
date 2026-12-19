# ml8s/liki

⭐ 108 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ml8s/liki) · [官网](https://liki.hk) · 个人维护 · 中文 README

**面向 AI 助手的中文命理技能：八字、紫微、六爻等可溯源排盘解读**

以 MCP 工具形式接入 Claude、Codex、Cursor 等 MCP 宿主的命理技能，覆盖八字、紫微斗数、六爻、奇门遁甲、风水、择日与中文命名。排盘由天文历法引擎完成，命例解读从含 829 条断言的真值表命中并附带典籍出处；出生时辰不明时通过候选集加已知事件做时辰校准，输出结构化 JSON。安装依赖 Node.js 跑 npx，技能本身连接托管 MCP 端点，无本地运行时依赖。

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

- 天文引擎排盘，与 lunar-python、sxtwl、bazi-calculator 等三套实现交叉校验
- 解读命中 829 条真值表断言并引用典籍出处，同题同答
- 出生时辰不明时按候选集与真实事件校准，证据不足会标注
- 标准 MCP 工具形态，输出结构化 JSON 与 SHA-256 摘要

## 适用场景

- 让 AI 助手读取我的八字或紫微命盘
- 搬家、换工作等事项的择日咨询
- 给宝宝取一个符合五行喜用的名字
- 在 Claude/Cursor 里直接起卦做六爻占断

## 场景标签

 · 领域:传统文化/命理工具

## 证据(README 行号)

> L22: Liki Skill is the assistant-facing distribution of **Liki Astrology**. It is powered by a
> L30: The wire protocol is MCP Streamable HTTP.
> L50: Works in Claude Code, Codex, Cursor, WorkBuddy, and any MCP-compatible assistant or IDE.

## 星数曲线

```mermaid
xychart-beta
    title "ml8s/liki 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 104 --> 110
    line [105, 106, 108, 109, 108, 109, 108, 109, 108, 108]
```

2026-11-20 105 → 2026-12-19 108（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0edff098e2e3` · [字段定义](../../DATASET.md)*
