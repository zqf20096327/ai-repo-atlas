# frandika06/docs-ai

⭐ 257 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/frandika06/docs-ai) · [官网](https://docs-ai.codingers.id) · 组织维护

**给 AI 编码代理的即用型 AGENTS.md 规则集**

以纯 Markdown 形式提供的规则集（ai-rules/ 文件夹），复制到项目根目录后，各类可读取 AGENTS.md 的编码代理（CLI 与 IDE 形态）按统一规则工作：先写计划再编码、有测试证据才算完成、内置 OWASP 与 ISO 27001 安全基线、UUID 主键企业数据模型与分层代码结构。代理的输出文档写入独立目录，规则集本身只读；提供 check.sh 校验脚本与 update.sh 升级脚本。文档提供英文与印尼文版本。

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

- 一套 AGENTS.md 规则适配多种代理（CLAUDE.md/.cursor/rules 等入口文件被指回 AGENTS.md）
- 内置安全基线：OWASP Top 10、OWASP API Security Top 10、ASVS L2、ISO/IEC 27001
- check.sh 一条命令校验放置位置、暂存文件、密钥泄漏、AI 署名与文档新鲜度
- update.sh 从 GitHub 发布版升级，带备份、回滚与 --repair 选项

## 适用场景

- 在新项目中让 AI 代理按统一规范规划、编码与测试
- 为存量应用补齐文档与规划（Adoption/Docs migration 场景）
- 团队需要把安全与数据模型基线写入代理工作流

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L22: `docs-ai` is a drop-in rulebook that makes AI coding agents (Claude Code, Codex, Gemini CLI, Cursor, Copilot, OpenC
> L26: - **A working contract** — clear rules for git, commits, releases, scope and honesty (`ai-rules/AGENTS.md`)
> L32: - **Plan before code, QA before done** — every feature gets a written spec with acceptance criteria before coding; 

## 星数曲线

```mermaid
xychart-beta
    title "frandika06/docs-ai 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 227 --> 259
    line [229, 235, 252, 255, 256, 257, 257]
```

2026-12-21 229 → 2026-12-30 257（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `8cd73194c409` · [字段定义](../../DATASET.md)*
