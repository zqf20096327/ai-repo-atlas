# foreverse-app/character-card-skills

⭐ 52 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/foreverse-app/character-card-skills) · [官网](https://foreverse.app) · 组织维护 · 中文 README

**为角色卡作者提供 agent 技能、18 张原创角色卡与 AI 味检测工具**

面向角色扮演卡（character card）作者的技能与内容仓库：包含四个 SKILL.md 技能（中文原生与英文原生写卡技能、聊天质量诊断、语料风格融合），47 个题材 playbook、封面风格指南与标注示例卡；18 张原创卡（12 中 6 英）以 card.md 源文件、v2 JSON 与 PNG 内嵌三种格式发布，可导入 SillyTavern、Foreverse 及任何 chara_card_v2/v3 前端。附带 Python 3.9+ 零第三方依赖的打分、AI 味扫描与格式转换工具，CI 在每次 push 时回归测试。技能经 git clone 后在 Claude Code/Cursor/Codex/Gemini CLI 中运行，Foreverse 应用内建同一套技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四个自包含 SKILL.md 技能，遵循开放 SKILL.md 约定，可在 Claude Code/Cursor/Codex/Gemini CLI 运行
- 18 张原创角色卡同时提供 v2 JSON 与 PNG 内嵌格式，含 lorebook 与备选问候
- 8 维打分器（中/英各自校准）与确定性 AI 味检测器，Python 3.9+ 零第三方依赖
- 基于盲评实验建立规则化写卡纪律与反抄袭滑窗检查工具

## 适用场景

- 用 agent 技能辅助撰写符合社区规范的角色卡
- 把现成 PNG/JSON 角色卡导入 SillyTavern 或手机端使用
- 诊断'聊起来感觉不对'的角色卡并按症状表修改
- 用检测器扫描文本中的 AI 味模式

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Agent skills, 18 original character cards, and calibrated AI-flavor detectors for roleplay card authors — including,
> L19: |`skills/character-card-author/`|The Chinese-native authoring skill: four-axis positioning → 47 genre playbooks → f
> L24: |`tools/`|`score_card.py` (8-dimension scorer, zh calibration) · `score_card_en.py` (8-dimension scorer, English ca

## 星数曲线

```mermaid
xychart-beta
    title "foreverse-app/character-card-skills 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-28", "2027-01-02"]
    y-axis "stars" 41 --> 53
    line [42, 43, 44, 45, 46, 47, 48, 49, 51, 52, 52]
```

2026-12-04 42 → 2027-01-02 52（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `657ff12ad0fc` · [字段定义](../../DATASET.md)*
