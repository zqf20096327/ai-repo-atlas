# frandika06/docs-ai

⭐ 255 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/frandika06/docs-ai) · [官网](https://docs-ai.codingers.id) · 个人维护 · 中文 README

**给 AI 编码 agent 的即插 AGENTS.md 规则集**

一份可复制的 Markdown 规则集（ai-rules/ 文件夹），放入项目根目录后被 Claude Code、Codex、Cursor、Gemini CLI 等 AI 编码 agent 读取，约束其工作流程：先写规格再编码、测试通过才算完成、默认应用 OWASP/ISO 27001 安全基线、UUID 主键等数据模型规范、提交与分支流程规则。各工具的专属入口文件（CLAUDE.md 等）通过一行指针统一指向 AGENTS.md。支持 9 种工作场景（新项目、旧系统改造、合并、维护、服务器运维等），规则集本身对 agent 只读，定制写入独立配置文件。提供英文与印尼文两个版本。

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

- 单文件夹复制安装，兼容任何能读取 AGENTS.md 的 agent
- 默认安全基线：OWASP Top 10/API Security/ASVS L2/ISO 27001
- 9 个预定义场景提示词：新项目、旧系统审计、合并、维护、服务器运维等
- check.sh 一条命令检查文件放置、暂存文件、密钥与文档时效

## 适用场景

- 新项目让 AI agent 按统一规范从规划开始开发
- 审计并迁移无文档的遗留系统
- 对已有项目补充规划与文档结构而不改动代码
- 用 agent 做服务器运维并留档

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Works with Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Oh My Pi (omp), Windsurf, Cline, Roo Co
> L20: `docs-ai` is a drop-in rulebook that makes AI coding agents (Claude Code, Codex, Gemini CLI, Cursor, Copilot, OpenC

## 星数曲线

```mermaid
xychart-beta
    title "frandika06/docs-ai 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 227 --> 257
    line [229, 235, 252, 255]
```

2026-12-21 229 → 2026-12-24 255（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9ae1a41fa394` · [字段定义](../../DATASET.md)*
