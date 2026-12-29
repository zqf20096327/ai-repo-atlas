# solplum/high-confidence-mingli-skill

⭐ 15 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/solplum/high-confidence-mingli-skill) · 个人维护 · 中文 README

**面向个人用户的 AI 命理排盘技能：三盘互参并实查古籍**

以 Claude 技能形式提供的命理分析工具：先由脚本精确排出八字、紫微斗数、七政四余三张盘面，再从内置的 1,508 条历代命理原典库中实查引文出处，输出互证后的解读。三盘结论对照以避免单一体系以偏概全；出生信息与复盘记录存于本地目录，不上传网络。安装需 git clone 到 ~/.claude/skills 目录；紫微排盘引擎依赖 Node.js（可选，缺省时其余两盘仍可用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三套命理体系同时排盘并交叉互证
- 内置 1,508 条清洗校对的古籍原典，引文可实查出处
- 排盘脚本含 Meeus 节气、iztro、恒星制真太阳时等计算
- 个人档案与历史记录本地隔离存储

## 适用场景

- 生成三盘互参的完整命盘详批
- 查询某格局在古籍原典中的原文表述
- 以原典依据核对网上流传的命理说法

## 场景标签

 · 领域:文化/占卜工具

## 证据(README 行号)

> L7: **先由程序把八字、紫微斗数、七政四余三张盘面算准，再实实在在翻查历代古籍原典互相印证——用平和克制的语言，帮你把命盘读成能落地的现实参考。**
> L16: - **引用的每句古文都查得到出处**：内置经过清洗校对的历代命理原典库（1,508 条实录，覆盖《穷通宝鉴》《子平真诠》《滴天髓阐微》《紫微斗数全书》《张果星宗》等），用到哪句就实查哪句，绝不凭印象编造。
> L37: git clone https://github.com/solplum/high-confidence-mingli-skill.git ~/.claude/skills/high-confidence-mingli-skill

## 星数曲线

```mermaid
xychart-beta
    title "solplum/high-confidence-mingli-skill 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-29"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-11-30 12 → 2026-12-29 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f30be4cf05ae` · [字段定义](../../DATASET.md)*
