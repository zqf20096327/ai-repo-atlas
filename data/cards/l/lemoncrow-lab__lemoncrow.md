# lemoncrow-lab/lemoncrow

⭐ 70 · Python · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/lemoncrow-lab/lemoncrow) · [官网](https://lemoncrow.com) · 组织维护

**为 Claude Code 等编程代理提供本地代码智能与变更评审的运行时**

提供两个互联产品面：Workspaces 为用户已有的 Claude Code、Codex、OpenCode、Cursor 注入本地仓库代码智能与 LemonCrow 工具，不替换宿主代理；Review 将人工评审状态作为持久对象，支持内容锚定的已读标记、评论重定位、变更增量重审与 GitHub Action 的 PR 评审（带费用上限）。本地模式不开监听端口、不上传源码、无需账号；Pro 计划提供托管检索，企业版可将引擎部署在客户自有基础设施。默认评审确定性执行、不调用模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- lc with/rt enable 为 Claude Code、Codex、OpenCode 附加 Workspaces Lite 本地代码智能
- 评审标记锚定内容而非行号，代理改码后已审部分保留、变更部分回队
- 默认 lc review 不调用模型；AI 评审仅作提示，不输出 SAFE TO MERGE
- GitHub Action 按 PR 增量重审，默认 $3.00 模型花费上限

## 适用场景

- 给现有编程代理补充本地仓库检索与工具
- 评审 AI 代理产生的代码变更并跨修订保留人工判断
- 在 CI 中对每个 pull request 做增量 AI 评审

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Workspaces gives Claude Code, Codex, OpenCode, and Cursor useful local repository
> L11: **LemonCrow has two connected products:** Workspaces improves the agent's repository
> L81: Workspaces Lite is the open-source local mode of Workspaces for Claude Code, Codex, OpenCode,

## 星数曲线

```mermaid
xychart-beta
    title "lemoncrow-lab/lemoncrow 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2026-12-28", "2027-01-01"]
    y-axis "stars" 69 --> 73
    line [71, 72, 71, 70, 70]
```

2026-12-03 71 → 2027-01-01 70（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `418e54d11290` · [字段定义](../../DATASET.md)*
