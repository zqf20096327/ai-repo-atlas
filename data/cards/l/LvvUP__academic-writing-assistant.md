# LvvUP/academic-writing-assistant

⭐ 30 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/LvvUP/academic-writing-assistant) · 个人维护 · 中文 README

**面向各学科学者的学术写作 Skill：润色去 AI 味且不改动数据结论**

一份可安装在多个 AI Agent 平台的学术写作 Skill，覆盖论文润色与去 AI 味、中英互译、章节起草、学位论文与基金申请、审稿回复、投稿材料整理。核心机制是保真契约：锁定数值、引用、公式等不可改动内容，按 L1/L2/L3 分级列出主张级修改，由作者决定是否采用；另含 67 组术语对照与 4 个本地核查脚本。依赖 Python 3.9+ 与 Git，通过仓库自带脚本安装到各平台技能目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保真契约：锁定数值/引用/公式，主张级修改单独列出由作者决定
- 去 AI 味改写：移除高频套话，保留承重限定词
- 支持 Claude Code、Codex、Grok Build、OpenCode、WorkBuddy、Antigravity、Pi 七个平台
- 含 4 个本地核查脚本与 install/verify/update/uninstall 安装流程

## 适用场景

- 润色论文摘要与正文，去掉套话且保留数据和限定词
- 中英互译时保持主张强度不被夸大或弱化
- 起草审稿回复信，区分已完成与计划中的修改
- 整理学位论文章节、开题报告与基金申请书

## 场景标签

`AI 写作` `科研工具` · 领域:内容生成

## 证据(README 行号)

> L7: 适用于各学科的**学术写作 Skill**：论文润色与去 AI 味 · 中英互译 · 章节起草 · 学位论文与基金申请 · 审稿回复 · 投稿材料
> L28: Academic Writing Assistant 给 AI 一份**保真契约**和一套**自然表达准则**：去掉空洞套话与机械过渡，让文字回到克制、具体的学者写法；同时锁死数值、引用与证据边界，涉及主张强度的修改必须单独列出，
> L8: 一份 Skill，可在 Claude Code、Codex、Grok Build、OpenCode、WorkBuddy、Antigravity、Pi 中使用。

## 星数曲线

```mermaid
xychart-beta
    title "LvvUP/academic-writing-assistant 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-24"]
    y-axis "stars" 23 --> 31
    line [24, 25, 26, 28, 29, 30, 30]
```

2026-11-25 24 → 2026-12-24 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `12c8b6974f35` · [字段定义](../../DATASET.md)*
