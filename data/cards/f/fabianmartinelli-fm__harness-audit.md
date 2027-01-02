# fabianmartinelli-fm/harness-audit

⭐ 11 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/fabianmartinelli-fm/harness-audit) · [官网](https://github.com/fabianmartinelli-fm/harness-audit#readme) · 个人维护

**审计并精简 AI 编码项目 harness 的 Agent Skill，量化上下文开销**

以 Agent Skill 形式安装到 Claude Code、Codex、Cursor、Antigravity CLI 中，对项目的 CLAUDE.md、AGENTS.md、GEMINI.md、规则、skills、hooks、文档与 Obsidian 笔记做基线测量、8 维评分与重构：迁移内容而非删除、按风险分级审批、在独立 git 分支执行，并安装放置地图、keeper skill、hooks、pre-commit 与可选 CI 的维护层。重负载由确定性 Python 脚本完成，仅依赖 Python 3.9+ 标准库与 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- diagnose/apply/verify/check 四个命令覆盖测量、重构、验证与巡检
- 变更按低/中/高风险分级审批，内容迁移而非删除，预算只减不增
- AGENTS.md 为单一事实源，CLAUDE.md 通过 @AGENTS.md 导入，.harness/ 由 sync.py 生成
- 支持仓库内/外 Obsidian vault 三种布局，索引由 frontmatter 生成

## 适用场景

- 降低 AI 编码会话启动时加载的上下文 token 量
- 治理多份指令文件重复、规则无作用域导致的膨胀
- 让团队与 CI 在未安装 skill 的情况下保持项目结构不回退
- 审计 Obsidian 笔记库使其对 agent 可检索

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L13: harness-audit is an Agent Skill that audits the harness of a software project (CLAUDE.md, AGENTS.md, GEMINI.md, rul
> L50: 2. **Measures a baseline.** Tokens loaded per agent, per layer (always-on, conditional, on demand), plus runtime nu
> L169: **Models.** The skill depends on the agent, not on a specific model. Use a frontier model for `diagnose` and `appl

## 星数曲线

```mermaid
xychart-beta
    title "fabianmartinelli-fm/harness-audit 星数(近 4 点)"
    x-axis ["2026-10-22", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 12
    line [7, 10, 11, 11]
```

2026-10-22 7 → 2027-01-02 11（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `50da91c63b90` · [字段定义](../../DATASET.md)*
