# omnifaces/claude-faces-expert

⭐ 32 · Shell · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/omnifaces/claude-faces-expert) · 组织维护

**为 Claude Code 注入 Jakarta Faces 知识库的知识包**

由 OmniFaces 维护、由 BalusC 基于其 Stack Overflow 答案整理的 Jakarta Faces 知识库：以 Markdown 规则文件和两个技能（/faces-review 代码审查、/faces-migrate 版本迁移）形式存在，覆盖术语、view state、CDI、作用域、生命周期、转换校验等主题及 6 类常见错误的诊断决策树。通过 curl 安装脚本复制到 .claude/ 目录并在 CLAUDE.md 中添加引用即可生效，另提供 GitHub Copilot、Cursor、Codex、OpenCode、Antigravity 的专用安装器；需要 git 与 POSIX shell。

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

- 核心规则文件加 6 个主题文件，含 6 类常见错误的诊断决策树
- /faces-review 与 /faces-migrate 两个技能（Claude Code 与 Cursor 可用）
- 支持项目级与用户级两种安装范围，更新与安装同命令且幂等
- 为 6 种编码代理各提供专用安装器并处理各自的引用/内联差异

## 适用场景

- 让 Claude Code 编写 Jakarta Faces 代码时默认遵循最佳实践
- 对现有 Faces 代码做规则审查
- 在 Faces 版本间迁移代码
- 遇到 ViewExpiredException 等常见错误时按决策树诊断

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Drop-in Jakarta Faces knowledge base for Claude Code, with installers for GitHub Copilot, Cursor, Codex, OpenCode an
> L6: Makes the coding agent more aware of Jakarta Faces (formerly JSF) best practices, common pitfalls, and diagnostic de
> L25: |`.claude/faces/rules.md`|Core rules: terminology, view state, namespaces, CDI, scopes, page authoring, resources, 

## 星数曲线

```mermaid
xychart-beta
    title "omnifaces/claude-faces-expert 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-27", "2026-12-02", "2026-12-11"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-11-12 29 → 2026-12-11 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fb0805a64d46` · [字段定义](../../DATASET.md)*
