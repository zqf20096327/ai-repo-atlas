# lufox-digital/jira-skill

⭐ 93 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/lufox-digital/jira-skill) · 组织维护

**给 AI agent 用的 Jira 集成技能插件：管理 issue、工时与迭代**

为 Claude Code 及兼容 Agent Skills 标准的 agent 提供的 Jira 集成插件，含两个技能：jira-communication 通过 Python CLI 脚本执行 Jira API 操作（issue 读写、JQL 搜索、工时记录、评论、Sprint/Board 操作、附件下载等），jira-syntax 处理 Wiki 标记语法、模板与校验。脚本经 Bash 调用、无需 MCP 与 Docker，支持 Jira Server/DC 与 Cloud 双部署，凭据经环境文件配置，写操作支持 --dry-run 预览。安装途径含 marketplace、git clone、npx、composer、npm 等多种。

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

- 两个技能：API 操作 CLI 与 Wiki 语法模板校验
- 覆盖 issue/搜索/工时/评论/Sprint/Board 等 Jira 操作，支持 Server/DC 与 Cloud
- Bash 调用脚本，零 MCP 开销，写操作支持 --dry-run
- 遵循 Agent Skills 开放标准，可在多种兼容 agent 上使用

## 适用场景

- 让 AI agent 按自然语言查询和更新 Jira issue
- 在开发流程中用 agent 记录工时、切换 issue 状态
- 用 JQL 搜索项目中的开放 bug 并整理结果
- 校验和生成 Jira Wiki 标记文本

## 场景标签

 · 领域:开发者工具/项目管理集成

## 证据(README 行号)

> L7: A Claude Code plugin providing comprehensive Jira integration through two specialized skills.
> L20: The skills contained in this plugin follow the Agent Skills open standard originally developed by Anthropic and rel
> L32: - **Zero MCP overhead** - Scripts invoked via Bash, no tool descriptions loaded

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/jira-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-09"]
    y-axis "stars" 92 --> 94
    line [93, 93]
```

2026-12-05 93 → 2026-12-09 93（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `7b15756be4a8` · [字段定义](../../DATASET.md)*
