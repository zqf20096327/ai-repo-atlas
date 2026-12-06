# kochetkov-ma/claude-brewcode

⭐ 42 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/kochetkov-ma/claude-brewcode) · [官网](https://doc-claude.brewcode.app/) · 个人维护

**Claude Code 插件套件：技能/代理编写、语义搜索、深度审查**

面向 Claude Code 的插件套件，含 4 个插件、27 个技能、10 个代理，另附 3 个单命令 mods。功能覆盖提示占位符（++r 注入审查块）、skill/agent/hook 编写与同步命令、按项目生成领域子代理团队、文档同步钩子、发布到 BrewPage、语义代码搜索（semble MCP）、子代理预算守卫与任务板等。安装走 claude plugin marketplace 命令，要求 Claude Code 2.1.301+，mods 的钩子需 Node.js 14.13.1+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ++r 占位符发送前预览审查块，/placeholders 自定义
- /brewcode:skills 与 /brewcode:agents 创建并同步技能与代理
- /brewcode:teams-setup 生成六段式档案的领域子代理团队
- docsync 钩子在文档过期时阻断并提示同步

## 适用场景

- 为 Claude Code 项目批量编写和维护 skills/agents/rules
- 合并前运行多阶段深度代码审查
- 让文档随代码变更保持更新并对外发布

## 场景标签

`提示工程` `代码审查` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Claude Code plugin suite.** Keeps big tasks on track: bounded units, a six-field brief per spawn, the plan re-anc
> L18: ❗ **Update Claude Code first:** mods need Claude Code 2.1.301 or newer. Run `claude update`, restart, then paste th

## 星数曲线

```mermaid
xychart-beta
    title "kochetkov-ma/claude-brewcode 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-22", "2026-11-30", "2026-12-05", "2026-12-06"]
    y-axis "stars" 37 --> 43
    line [38, 39, 40, 41, 42, 42]
```

2026-11-06 38 → 2026-12-06 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `843092250989` · [字段定义](../../DATASET.md)*
