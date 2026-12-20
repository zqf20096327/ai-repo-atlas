# MHRabea/tagteam-ai

⭐ 5 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/MHRabea/tagteam-ai) · [官网](https://www.npmjs.com/package/tagteam-ai) · 个人维护

**在多个 AI 编码代理之间以 Git 校验交接保存任务上下文的 CLI**

本地 CLI 工具（npm/brew/scoop 安装），在 AI 编码代理会话中断、压缩或切换代理时保存结构化交接记录，内容含任务、已完成步骤、下一步、测试状态；保存前与 Git 状态比对做漂移检测，并支持路径级约束规则在会话中拦截、交接时标记、CI 中失败 PR。支持 Claude Code、Codex、Gemini CLI、Cursor、Aider 等 8 种代理的 hook/MCP/规则文件接入，用户使用自己的账号与密钥，数据保存在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化交接：任务、下一步、测试状态与未验证项
- 漂移检测：交接后仓库有新提交/改动即警告
- 路径约束规则支持会话拦截、交接标记与 GitHub Action CI 检查
- 通过 hook、MCP 服务器或规则文件接入 8 种编码代理

## 适用场景

- 会话被上下文压缩或用量限制中断后从确切下一步继续
- 在同一任务上从 Claude Code 切换到 Codex 而不重述项目
- 恢复崩溃会话到最近的本地检查点
- 用 CI 规则防止代理改动受保护的代码路径

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: tagteam (`npm i -g tagteam-ai`) saves a Git-checked handoff for the next coding session. Use it after compaction, wh
> L15: Works with **Claude Code, Codex, Gemini CLI, Antigravity, Cursor, OpenCode, Cline and Aider**, on your own logins a
> L156: tagteam fixes all four with a small local CLI.

## 星数曲线

```mermaid
xychart-beta
    title "MHRabea/tagteam-ai 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-06 3 → 2026-12-20 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `20b6f9561f2a` · [字段定义](../../DATASET.md)*
