# frandika06/docs-ai

⭐ 235 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/frandika06/docs-ai) · 个人维护 · 中文 README

**给 AI 编码代理的可即插即用 AGENTS.md 规则集**

docs-ai 是一套以纯 Markdown 编写的 AGENTS.md 规则集，复制 ai-rules/ 文件夹到项目根目录后，供 Claude Code、Codex、Cursor 等可读取 AGENTS.md 的编码代理遵循；各代理自有入口文件（CLAUDE.md、.cursor/rules 等）通过一行指针指向 AGENTS.md。规则覆盖 git 分支与提交、OWASP 与 ISO 27001 安全基线、UUID 数据模型、先规划后编码与测试后完成等约束，代理将文档写入独立输出目录且不可修改规则本件。提供 9 种使用场景与示例项目，支持英语与印尼语。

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

- 纯 Markdown 规则集，复制文件夹即可接入任意可读 AGENTS.md 的代理
- 内置 OWASP Top 10、OWASP ASVS Level 2、ISO/IEC 27001 安全基线与 LLM 应用 Top 10
- 先写规格后编码、测试通过才标记完成的 QA 门禁机制
- 提供 9 个场景（新项目、遗留系统改造、合并、维护、服务器运维等）与提示词示例

## 适用场景

- 用 AI 编码代理启动新项目时约束其规划、测试与提交行为
- 对已有项目让代理先审计再补充文档与规划
- 多套 AI 编码工具共用同一套项目规则
- 用代理执行服务器运维与月度报告等非编码任务

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Works with Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Oh My Pi (omp), Windsurf, Cline, Roo Co
> L20: `docs-ai` is a drop-in rulebook that makes AI coding agents (Claude Code, Codex, Gemini CLI, Cursor, Copilot, OpenC
> L30: - **Plan before code, QA before done** — every feature gets a written spec with acceptance criteria before coding; 

## 星数曲线

```mermaid
xychart-beta
    title "frandika06/docs-ai 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 228 --> 236
    line [229, 235]
```

2026-12-21 229 → 2026-12-22 235（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3cbb40c12328` · [字段定义](../../DATASET.md)*
