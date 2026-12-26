# specailm5/arabic-writing-skill

⭐ 10 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/specailm5/arabic-writing-skill) · [官网](https://specailm5.github.io/arabic-writing-skill/) · 个人维护

**供 AI 代理使用的阿拉伯语写作技能包：剔除翻译腔**

基于 Ahmad Al-Ghamdi《العَرَنْجِيَّة》论著构建的 Agent Skills 格式技能包：以 SKILL.md 为核心，附阿拉伯语翻译腔词汇与替代表达对照表、风格转换参考表及前后改写示例（政治、行政、思想类文本），供 AI 代理在撰写与校订阿拉伯语文本时调用。提供 npx 一键安装、Windows/macOS/Linux 手动复制到 Claude Code/Codex/Antigravity 自动发现路径，以及把 SKILL.md 内容粘贴进网页端 System Prompt 的手动用法。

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

- SKILL.md + 词汇/风格参考表 + 前后改写示例的标准 Agent Skills 结构
- npx skills add 一条命令安装到 Claude Code、Codex、Opencode、Cursor、Gemini 等环境
- 提供 .claude/skills 与 .agents/skills 自动发现路径及本地项目级安装脚本
- 可手动将 SKILL.md 作为 System Prompt / Custom Instructions 使用

## 适用场景

- 让 Claude Code/Codex 写作或校订阿拉伯语文本时自动遵循该技能
- 把 SKILL.md 粘贴到 ChatGPT/Claude/Gemini 网页端自定指令中
- 校订阿拉伯语译文，剔除英文直译句式（如 قام بزيارة 改为 زار）

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Arabic writing skill for AI agents** — strips English calques and translated phraseology (العَرَنْجِيَّة) from Ara
> L31: │ ├── SKILL.md # الدليل الأساسي للمهارة (الأصول والأوامر والنواهي)
> L33: │ │ ├── vocabulary_and_idioms.md # معجم الألفاظ والتعابير العرنجية وبدائلها الفصيحة

## 星数曲线

```mermaid
xychart-beta
    title "specailm5/arabic-writing-skill 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-10-29", "2026-11-06", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 12
    line [5, 6, 5, 10, 11, 10, 10]
```

2026-10-18 5 → 2026-12-26 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `af04c546e51a` · [字段定义](../../DATASET.md)*
