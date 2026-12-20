# XCode-NLP/KodaSkills

⭐ 29 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/XCode-NLP/KodaSkills) · [官网](https://kodacode.ru) · 组织维护

**Koda AI 助手的 Agent 技能集合仓库（俄语）**

为 KodaCode AI 助手（JetBrains/VSCode 插件与 koda-cli）提供的技能集合：技能为 SKILL.md 格式的可复用指令集，任务匹配描述时由模型加载对应工具与完整说明。README 给出技能目录约定（插件/CLI/.agents 三种路径）、全局与项目级安装方式、npx skills 安装命令，以及 SKILL.md 的 YAML frontmatter 规范、标签规则和 metadata.json 自动生成流程（GitHub Actions + Makefile）。仓库内容以 MIT 许可发布。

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

- SKILL.md 技能格式：YAML frontmatter 元数据、名称命名规则、必含 SKILL.md 的目录约定
- 插件/CLI/.agents 三种安装路径，支持全局与项目级安装
- npx skills add 命令安装，支持单技能与交互式安装
- metadata.json 由 GitHub Actions 自动生成并校验，含 sha256/size/revision 完整性信息

## 适用场景

- 为 Koda 插件或 koda-cli 添加可复用的 agent 技能
- 按标签在技能目录中筛选与检索技能
- 参照其规范编写和发布自定义 SKILL.md 技能

## 场景标签

`AI 助手` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Коллекция навыков (skills) для AI-ассистента Koda.
> L13: **Навыки** — это переиспользуемые наборы инструкций для агента, которые помогает сфокусироваться на конкретных знан
> L108: Теги описывают тему, язык, бренд или стек навыка и позволяют фильтровать каталог маркетплейса.

## 星数曲线

```mermaid
xychart-beta
    title "XCode-NLP/KodaSkills 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-20"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-21 26 → 2026-12-20 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `730ea5c74b65` · [字段定义](../../DATASET.md)*
