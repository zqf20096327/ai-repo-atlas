# lufox-digital/jira-skill

⭐ 94 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/lufox-digital/jira-skill) · 组织维护

**让 AI agent 操作 Jira 的插件：issue/工时/sprint CLI 技能集**

为 Claude Code 及兼容 Agent Skills 标准的 AI agent 提供的 Jira 集成插件，包含 jira-communication（Python CLI 脚本执行 issue 查询、创建、评论、工时、sprint、board、附件等 API 操作）与 jira-syntax（wiki 标记语法与模板校验）两个技能。脚本经 Bash 调用、无需 MCP 容器，支持 Jira Server/DC 与 Cloud，凭据经环境文件配置，写操作支持 --dry-run 预览。提供 marketplace、skills 目录、npx、composer、npm 等多种安装途径；npx 方式不安装 hooks。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个技能：API 操作 CLI 脚本与 wiki 语法校验
- 支持 Claude Code、Cursor、GitHub Copilot 等 Agent Skills 兼容平台
- Bash 调用脚本，无 MCP 容器启动开销
- 兼容 Jira Server/DC 与 Cloud，写操作支持 --dry-run

## 适用场景

- 在 Claude Code 中用自然语言查询和更新 Jira issue
- 通过 agent 记录工时、管理 sprint 与看板
- 在多平台 AI agent 中复用同一套 Jira 技能包

## 场景标签

 · 领域:开发工具/项目管理集成

## 证据(README 行号)

> L7: A Claude Code plugin providing comprehensive Jira integration through two specialized skills.
> L20: The skills contained in this plugin follow the Agent Skills open standard originally developed by Anthropic and rel
> L32: - **Zero MCP overhead** - Scripts invoked via Bash, no tool descriptions loaded

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/jira-skill 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-22", "2026-12-28"]
    y-axis "stars" 92 --> 95
    line [93, 94, 94]
```

2026-12-05 93 → 2026-12-28 94（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `2a3fe748fffc` · [字段定义](../../DATASET.md)*
