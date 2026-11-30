# ml8s/liki

⭐ 108 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/ml8s/liki) · [官网](https://liki.hk) · 个人维护 · 中文 README

**面向 AI 助手的中文命理技能：八字紫微六爻等可溯源排盘**

Liki Skill 将 liki.hk 命理引擎以 MCP 技能形式接入 Claude、Codex、Cursor 等支持 MCP 的助手与 IDE，覆盖八字、紫微斗数、六爻、奇门遁甲、风水、择日与中文起名。排盘由天文引擎计算，与 lunar-python、sxtwl、bazi-calculator 三实现交叉校验；论断从含 829 条断言的真值表命中并附古籍出处，出生时辰不明时按已知事件校准。协议为 MCP Streamable HTTP，使用托管端点，无需 API key。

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

- 天文引擎排盘，与三个开源实现交叉校验（all_oracles_must_agree）
- 829 条真值表断言输出论断并引用《三命通会》等古籍出处
- 出生时辰候选集校准流程，证据不足时明确标注
- 标准 MCP 工具与结构化 JSON 输出，可嵌入自有产品

## 适用场景

- 在 AI 助手里排八字命盘并获得带出处的解读
- 用六爻占卜或奇门遁甲咨询具体决策
- 为搬家、开业等挑选日期
- 为宝宝按五行起名

## 场景标签

 · 领域:传统文化/命理工具

## 证据(README 行号)

> L22: Liki Skill is the assistant-facing distribution of **Liki Astrology**. It is powered by a
> L30: The wire protocol is MCP Streamable HTTP.
> L128: Yes — and in any host that supports MCP. The skill ships as standard MCP tools with structured JSON output, so dev

## 星数曲线

```mermaid
xychart-beta
    title "ml8s/liki 星数(近 14 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 87 --> 111
    line [94, 95, 96, 95, 89, 98, 101, 103, 105, 106, 108, 109, 108, 108]
```

2026-10-28 94 → 2026-11-30 108（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d53e0191ee05` · [字段定义](../../DATASET.md)*
