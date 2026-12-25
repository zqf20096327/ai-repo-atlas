# XCode-NLP/KodaSkills

⭐ 29 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/XCode-NLP/KodaSkills) · [官网](https://kodacode.ru/skills) · 组织维护

**为 Koda AI 助手提供技能（skills）的集合仓库**

面向 Koda AI 助手的可复用技能集合：每个技能是一个含 YAML frontmatter 的 SKILL.md 指令包，任务匹配时由模型加载对应指令与工具。仓库说明三种安装路径（VSCode/JetBrains 插件、CLI、通用 .agents 目录），支持全局/本地安装与 npx skills 安装器，并通过 GitHub Actions workflow 自动生成 metadata.json（含 sha256、size、revision 等完整性字段），遵循 Agent Skills 规范，MIT 许可。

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

- SKILL.md 格式技能，含 frontmatter 元数据与命名规范
- npx skills 命令安装，支持全局/本地与单个技能安装
- GitHub Actions 自动生成 metadata.json 并做 schema 校验
- 技能标签（tags）支持目录过滤与检索

## 适用场景

- 给 Koda 助手安装业务领域技能（如商务邮件处理）
- 为 Koda 编写并提交符合规范的技能
- 通过 metadata.json 检索与过滤技能目录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Коллекция навыков (skills) для AI-ассистента Koda.
> L13: **Навыки** — это переиспользуемые наборы инструкций для агента, которые помогает сфокусироваться на конкретных знан
> L113: Теги описывают тему, язык, бренд или стек навыка и позволяют фильтровать каталог маркетплейса.

## 星数曲线

```mermaid
xychart-beta
    title "XCode-NLP/KodaSkills 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-25"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-26 26 → 2026-12-25 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f9d59b3dc916` · [字段定义](../../DATASET.md)*
