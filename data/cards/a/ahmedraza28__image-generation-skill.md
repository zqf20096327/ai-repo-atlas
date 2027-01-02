# ahmedraza28/image-generation-skill

⭐ 12 · MIT · 推送 2026-04-27 · [GitHub](https://github.com/ahmedraza28/image-generation-skill) · 个人维护

**教 agent 正确撰写文生图提示词的 Claude Code 技能**

一个 Claude Code 插件（也可作为独立 Agent Skill 安装），以纯 Markdown + YAML frontmatter 形式封装文生图提示词知识：六要素提示词骨架、摄影/插画等领域词汇、按输出模式（照片/logo/UI 原型图等）的写法、迭代编辑的 preserve-list 模式、调试清单与反模式、以及真正起作用的 API 参数。内容提炼自各家图像模型厂商公开的提示词指南。安装后按触发条件自动加载，SKILL.md 也可直接作为人工阅读的提示词参考。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六要素提示词骨架与厂商词汇表
- 覆盖照片、logo、图内文字、UI 原型图等多种输出模式的写法
- preserve-list 迭代编辑模式与调试清单、反模式清单
- 纯 Markdown 技能文件，兼容支持 Agent Skills 规范的多种运行时

## 适用场景

- 让 Claude Code 帮我写或调试文生图提示词
- 在 Codex/Gemini CLI 等 agent 中复用同一套提示词技能
- 直接当作提示词参考手册阅读学习

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Claude Code plugin (also installable as a standalone Agent Skill) that teaches your agent how to prompt modern tex
> L9: - The six-element prompt skeleton (subject, action, setting, composition, lighting, style)
> L49: The skill is plain Markdown with YAML frontmatter conforming to the Agent Skills specification. It works in any run

## 星数曲线

```mermaid
xychart-beta
    title "ahmedraza28/image-generation-skill 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-28 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d1fc21a440d4` · [字段定义](../../DATASET.md)*
