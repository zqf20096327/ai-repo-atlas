# Gilbert09/talyn

⭐ 30 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/Gilbert09/talyn) · [官网](https://talyn.dev) · 个人维护

**为开发者并行运行云端编码 agent 并托管 PR 到合并**

Talyn 是桌面与网页应用，面向把任务交给编码 agent 并负责落地合并的开发者：每个会话在独立云沙箱与分支上运行 Claude Code 或 Codex，可并排运行多个会话并各自产出 pull request；提供 PR 看板按优先级分诊、agent 修复失败检查/冲突/评审意见、合并队列、多评审代码审查、定时 Loops、SKILL.md 技能、MCP 服务器与 Slack 集成、公共 API。Agent 使用用户已有的 Claude 或 ChatGPT 订阅，无需 API key；当前仅支持 GitHub，处于公开 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个会话一个云沙箱 + 分支 + diff + 终端，可并行运行多个
- Agent 修复失败检查、合并冲突与评审评论并推送到同一分支
- PR 看板、合并队列与多评审代码审查流程
- 基于已有 Claude/ChatGPT 订阅运行，无需粘贴 API key

## 适用场景

- 并行给多个仓库任务各开一个编码 agent 会话
- 让 agent 自动修复失败 CI 并推送修复
- 用工作流和定时任务自动化 PR 事件处理
- 从 Slack 消息直接发起会话

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: Talyn is a desktop and web app for people who hand work to coding agents and then have to land it.
> L22: **Sessions.** Describe a task. Talyn makes a branch, starts a cloud sandbox and hands the task to Claude Code or Co
> L28: Agents run on your own Claude or ChatGPT subscription. You do not paste an API key and there is no metered token bi

## 星数曲线

```mermaid
xychart-beta
    title "Gilbert09/talyn 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-30", "2026-12-19"]
    y-axis "stars" 26 --> 31
    line [27, 29, 30, 30]
```

2026-11-20 27 → 2026-12-19 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `204665c0b122` · [字段定义](../../DATASET.md)*
