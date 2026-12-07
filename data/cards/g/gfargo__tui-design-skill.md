# gfargo/tui-design-skill

⭐ 50 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/gfargo/tui-design-skill) · [官网](https://griffen.codes/post/tui-design-skill-claude/) · 个人维护

**给编码 Agent 用的终端 UI/CLI 设计技能包**

一个供 Claude Code、Codex 等读取 skills 的编码 Agent 使用的技能包，内容为终端应用设计的参考资料：覆盖 Go/Rust/Python/TypeScript 四种语言的 TUI 生态库（Bubble Tea、Ratatui、Textual、Ink 等），采用两层加载机制——顶层 SKILL.md 提供工作流与路由表，各主题参考文档按需加载。包含布局审查的两项检查（杂乱审计、最小尺寸压力测试）、CLI 契约、测试金字塔与评审清单，并附带各 Agent 的安装路径表与已记录的评估结果。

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

- 两层按需加载：顶层 SKILL.md + 按主题读取的参考文档
- 覆盖 4 种语言的 TUI 生态库与 CLI 设计契约
- 每次布局审查自动执行杂乱审计与最小尺寸压力测试
- 记录各 Agent 安装路径及部分安装路径未验证的说明

## 适用场景

- 让 Agent 按设计规范生成或重构 TUI 应用
- 询问 Bubble Tea vs Ratatui 等库选型时触发参考
- 审查现有终端 UI 的布局与交互问题

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L8: An agent skill that helps coding agents design and build terminal apps: full-screen TUIs, interactive prompts, and p
> L49: The skill loads in two layers. A short `SKILL.md` carries the workflow, a routing table that says which reference t

## 星数曲线

```mermaid
xychart-beta
    title "gfargo/tui-design-skill 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-28", "2026-11-30", "2026-12-07"]
    y-axis "stars" 41 --> 51
    line [42, 45, 46, 47, 48, 49, 50, 50]
```

2026-11-07 42 → 2026-12-07 50（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7fc9f3fcc39d` · [字段定义](../../DATASET.md)*
