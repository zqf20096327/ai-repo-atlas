# lufox-digital/jira-skill

⭐ 94 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/lufox-digital/jira-skill) · 组织维护

**让 AI agent 操作 Jira 的技能插件：issue/工时/sprint 命令行**

面向 Claude Code 等 Agent Skills 兼容 agent 的 Jira 集成插件，含两个技能：jira-communication 通过 Python CLI 脚本执行 issue 读写、JQL 搜索、工时记录、附件下载、状态流转、评论、sprint/board 操作与字段/用户/链接查询；jira-syntax 提供 wiki 标记语法、模板与校验。脚本经 Bash 调用、无 MCP 与 Docker，支持 Jira Server/DC 与 Cloud，凭据通过环境文件配置，写操作支持 --dry-run 预览。提供 marketplace、skills 目录、npx、composer、npm 等多种安装途径。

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

- 两个技能覆盖 issue、JQL 搜索、worklog、sprint、board、评论、链接等操作
- 脚本经 Bash 调用，无 MCP 开销与 Docker 启动
- 遵循 Agent Skills 开放标准，兼容多平台 agent
- 写操作支持 --dry-run 预览，支持 Server/DC 与 Cloud

## 适用场景

- 让 Claude Code 里的 agent 代我查询和更新 Jira issue
- 通过对话记录工时、流转任务状态、查看 sprint
- 校验和生成 Jira wiki 标记文本

## 场景标签

 · 领域:开发者工具/项目管理集成

## 证据(README 行号)

> L7: A Claude Code plugin providing comprehensive Jira integration through two specialized skills.
> L13: |`jira-communication`|API operations via Python CLI scripts|
> L20: The skills contained in this plugin follow the Agent Skills open standard originally developed by Anthropic and rel

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/jira-skill 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-22", "2026-12-24"]
    y-axis "stars" 92 --> 95
    line [93, 94, 94]
```

2026-12-05 93 → 2026-12-24 94（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ff24baf6057e` · [字段定义](../../DATASET.md)*
