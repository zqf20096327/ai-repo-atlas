# LOGIN-TB/claude-skills

⭐ 95 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/LOGIN-TB/claude-skills) · 组织维护

**面向 Claude 用户的德语开源 Agent 技能集（SKILL.md 格式）**

以 SKILL.md 格式打包的 Claude 技能仓库，可通过 Claude Code 插件市场、手动复制到 ~/.claude/skills 或 ZIP 上传到 claude.ai/Desktop/Cowork 安装。包含德语自然化改写技能 vermenschlichen（基于维基社区 AI 写作特征清单，v1.3.0 处理证据标签措辞）、邮件可达性分析技能 zustellbarkeit（本地脚本按 RFC 8058 等规则机械判定）、Apple HIG 审计技能，以及 13 个 DACH 市场营销技能（改编自 MIT 许可的 upstream 仓库）。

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

- 提供 Claude Code 插件市场一键安装与手动复制两种方式
- zustellbarkeit 附带纯本地运行的检查脚本，不访问链接或图片
- DACH 市场营销套件含 13 个技能，标注 upstream 来源与改动
- apple-hig 基于 173 页 HIG 页面整理，附带本地 Python 校验器

## 适用场景

- 改写德语文稿，去除机器生成的语言模式
- 分析邮件为何进入垃圾箱
- 按 Apple HIG 对应用做 UI 审计
- 执行德语区 SEO 与 B2B 外联营销任务

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L3: Agent Skills zur freien Nutzung. Ein Skill ist eine Markdown-Datei mit Anweisungen, die Claude lädt, sobald sie zum 
> L89: Die dreizehn Skills sind kuratierte Bearbeitungen der MIT-lizenzierten `coreyhaines31/marketingskills`. Herkunft, g

## 星数曲线

```mermaid
xychart-beta
    title "LOGIN-TB/claude-skills 星数(近 11 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 81 --> 96
    line [82, 83, 85, 86, 87, 88, 89, 92, 93, 95, 95]
```

2026-11-12 82 → 2026-12-11 95（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `040ea4bf85ae` · [字段定义](../../DATASET.md)*
