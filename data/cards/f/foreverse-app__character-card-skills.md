# foreverse-app/character-card-skills

⭐ 51 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/foreverse-app/character-card-skills) · [官网](https://foreverse.app) · 组织维护 · 中文 README

**为角色卡作者提供 SKILL.md 技能、18 张角色卡与 AI 味检测工具**

面向角色扮演卡作者的资源库：包含中英两套角色卡写作技能（SKILL.md 约定，可在 Claude Code/Cursor/Codex/Gemini CLI 中运行）、47 个类型创作手册、12 张中文与 6 张英文原创角色卡（card.md 源文件 + v2 JSON + PNG 嵌入格式），以及 Python 编写的 8 维评分器与 AI 味检测脚本（Python 3.9+，无第三方依赖）。卡片可导入 SillyTavern 与 Foreverse。README 记录了 LLM 评审盲测实验（判定一致率 86%、正确率 12%）作为规则化方法论的依据，并声明技能基于中英文社区数据分别校准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 中英两套独立校准的写作技能与 47 个类型创作手册
- 18 张原创角色卡同时提供 card.md、v2 JSON 与 PNG 嵌入格式
- 8 维评分器（中/英各自校准）与独立的 AI 味检测脚本
- 工具无第三方依赖（Python 3.9+），CI 在每次推送时自动评分与往返转换

## 适用场景

- 在 Claude Code 等 agent 环境中按方法论撰写角色卡
- 用评分器给角色卡打分并检查红线项
- 把现成 PNG 卡导入 SillyTavern 或手机端前端
- 检测文本中的 AI 味模式

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L3: Agent skills, 18 original character cards, and calibrated AI-flavor detectors for roleplay card authors — including,
> L16: |`skills/character-card-author/`|The Chinese-native authoring skill: four-axis positioning → 47 genre playbooks → f
> L21: |`tools/`|`score_card.py` (8-dimension scorer, zh calibration) · `score_card_en.py` (8-dimension scorer, English ca

## 星数曲线

```mermaid
xychart-beta
    title "foreverse-app/character-card-skills 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 40 --> 52
    line [41, 42, 43, 44, 45, 46, 47, 48, 49, 51, 51]
```

2026-11-26 41 → 2026-12-25 51（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7b6345aee6f9` · [字段定义](../../DATASET.md)*
