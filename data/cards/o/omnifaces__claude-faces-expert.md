# omnifaces/claude-faces-expert

⭐ 32 · Shell · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/omnifaces/claude-faces-expert) · 组织维护

**给 Claude Code 等编码代理注入 Jakarta Faces 知识库**

面向 Java 服务器界面开发的编码代理知识库：以 Markdown 规则文件与两个技能的形式，为 Claude Code 提供 Jakarta Faces（原 JSF）的术语、作用域、CDI、生命周期、Ajax、常见错误诊断决策树等规则，覆盖 PrimeFaces 与 OmniFaces 专题。由 BalusC 依据其 Stack Overflow 常见问题整理。提供 shell 安装脚本，支持项目级与用户级两种范围，并附带 GitHub Copilot、Cursor、Codex、OpenCode、Antigravity 的专用安装器，各工具的引用/内联机制差异在 README 中有说明。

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

- 核心规则文件涵盖术语、view state、CDI、作用域、生命周期、Ajax、本地化与常见错误
- 6 种常见错误的诊断决策树（如 ViewExpiredException）
- /faces-review 与 /faces-migrate 两个显式调用技能（Claude Code 与 Cursor）
- 为 Copilot/Cursor/Codex/OpenCode/Antigravity 提供适配各自机制（内联/规则目录/skill 目录）的安装器

## 适用场景

- 让编码代理在 Jakarta Faces 项目里按最佳实践写代码
- 用 /faces-review 审查 Faces 代码中的错误与反模式
- 用 /faces-migrate 在 Faces 版本间迁移代码

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Drop-in Jakarta Faces knowledge base for Claude Code, with installers for GitHub Copilot, Cursor, Codex, OpenCode an
> L6: Makes the coding agent more aware of Jakarta Faces (formerly JSF) best practices, common pitfalls, and diagnostic de
> L25: |`.claude/faces/rules.md`|Core rules: terminology, view state, namespaces, CDI, scopes, page authoring, resources, 

## 星数曲线

```mermaid
xychart-beta
    title "omnifaces/claude-faces-expert 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-02", "2026-12-20"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-21 30 → 2026-12-20 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d6650d13abc6` · [字段定义](../../DATASET.md)*
