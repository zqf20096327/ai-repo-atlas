# lufox-digital/jira-skill

⭐ 94 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/lufox-digital/jira-skill) · 组织维护

**为 AI agent 提供 Jira 操作技能的插件：工单/工时/冲刺 CLI**

面向 Claude Code 及其他兼容 Agent Skills 标准的 AI agent 的 Jira 集成插件，包含 jira-communication 与 jira-syntax 两个技能：前者提供一组 Python CLI 脚本，覆盖 issue 查询/更新/创建、JQL 搜索、工时记录、评论、状态流转、冲刺与看板操作、附件下载、字段与用户查询；后者处理 wiki markup 语法、模板与校验。通过 Bash 调用脚本而非 MCP，支持 Jira Server/DC 与 Cloud 两种部署，凭据存于 ~/.env.jira。脚本可脱离 agent 直接用 uv 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个技能（jira-communication / jira-syntax）各自带 SKILL.md，由 agent 按上下文自动发现激活
- 通过 Bash 调用 Python 脚本，无 MCP 加载与 Docker 启动开销
- 覆盖 issue、worklog、sprint、board、comment、link 等 Jira 常用操作
- 写操作支持 --dry-run 预览，通用选项含 --json/--quiet/--env-file/--debug

## 适用场景

- 在 Claude Code 会话中用自然语言查改 Jira 工单与登记工时
- 让 AI agent 查询冲刺与看板状态并汇总评论
- 校验和生成 Jira wiki markup 内容

## 场景标签

 · 领域:开发工具/项目管理集成

## 证据(README 行号)

> L7: A Claude Code plugin providing comprehensive Jira integration through two specialized skills.
> L32: - **Zero MCP overhead** - Scripts invoked via Bash, no tool descriptions loaded
> L35: - **Jira Server/DC + Cloud** - Works with both deployment types

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/jira-skill 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-22", "2026-12-31"]
    y-axis "stars" 92 --> 95
    line [93, 94, 94]
```

2026-12-05 93 → 2026-12-31 94（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `baa420a5b670` · [字段定义](../../DATASET.md)*
