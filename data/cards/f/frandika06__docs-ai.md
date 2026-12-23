# frandika06/docs-ai

⭐ 252 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/frandika06/docs-ai) · 个人维护

**给 AI 编码 agent 的即用型 AGENTS.md 规则手册**

一份以纯 Markdown 编写的 AGENTS.md 规则集，复制 ai-rules/ 文件夹到项目根目录后，被 Claude Code、Codex、Cursor、Gemini CLI 等支持读取 AGENTS.md 的编码 agent 加载执行。规则覆盖 git 分支与提交约束、OWASP/ISO 27001 安全基线、UUID 主键数据模型、先计划后编码与 QA 门槛、分层文档同步，并要求 agent 的输出文档写入独立目录且不得改动规则本身。提供 9 种使用场景说明与英文/印尼文双语版本，自定义需通过 PROJECT_CONFIG 与 STANDING_RULES 文件而非修改规则集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 AGENTS.md 规则源，其他入口文件通过一行指针指向同一规则
- 内置 OWASP Top 10/ASVS L2/ISO 27001 安全与合规基线规则
- 先写规格再编码、测试证据前置的 QA 门槛机制
- 提供新项目、遗留系统改造、合并、运维等 9 种场景的提示词示例

## 适用场景

- 在新项目中让 AI 编码 agent 按固定工程规范工作
- 用 agent 审计并重写无文档的遗留应用
- 让 agent 管理服务器并生成运维与审计报告
- 将现有散乱文档迁移到统一的项目文档结构

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Works with Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Oh My Pi (omp), Windsurf, Cline, Roo Co
> L5: AI coding agents are fast, but left on their own they skip planning, forget tests, reach for auto-increment IDs and 
> L20: `docs-ai` is a drop-in rulebook that makes AI coding agents (Claude Code, Codex, Gemini CLI, Cursor, Copilot, OpenC

## 星数曲线

```mermaid
xychart-beta
    title "frandika06/docs-ai 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 227 --> 254
    line [229, 235, 252]
```

2026-12-21 229 → 2026-12-23 252（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `29a0707e85c0` · [字段定义](../../DATASET.md)*
