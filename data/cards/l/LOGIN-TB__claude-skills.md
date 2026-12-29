# LOGIN-TB/claude-skills

⭐ 95 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/LOGIN-TB/claude-skills) · 个人维护

**面向 Claude 用户的德语 SKILL.md 技能集合仓库**

LOGIN 维护的 Claude 技能合集，条目遵循 SKILL.md 标准，可在 Claude Code、Claude 应用与 API 中加载。包含四个自研技能组：德语自然化改写（vermenschlichen）、邮件投递可达性检查（含本地确定性脚本）、Apple HIG 审计（附 Python 校验器）、Claude Code 工作自检（gegenprobe 四命令），以及基于 MIT 许可上游项目改写的 13 个 DACH 营销技能。安装通过 Claude Code 插件市场命令注册本仓库完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 标准格式，兼容 Claude Code、Claude 应用与 API
- 邮件可达性技能附纯本地运行的确定性检查脚本，不抓取被检邮件的链接与图片
- Apple HIG 技能基于 173 个 HIG 页面整理，附本地 Python 审计结构校验器
- 13 个德语营销技能为 MIT 上游项目的策展改写，注明来源与差异

## 适用场景

- 改写德语文稿以去除模式化的 AI 写作痕迹
- 发送前检查邮件为何会被归入垃圾箱
- 按 Apple HIG 对应用做 UX 审计
- 让 Claude Code 对自己的完成结果做独立复核

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Agent Skills zur freien Nutzung. Ein Skill ist eine Markdown-Datei mit Anweisungen, die Claude lädt, sobald sie zum 
> L5: ## Enthaltene Skills
> L110: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "LOGIN-TB/claude-skills 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-24", "2026-12-27", "2026-12-29"]
    y-axis "stars" 88 --> 97
    line [89, 92, 93, 95, 96, 95, 95]
```

2026-11-30 89 → 2026-12-29 95（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a3ca54658094` · [字段定义](../../DATASET.md)*
