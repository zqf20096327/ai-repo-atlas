# griffinwork40/agent-afk

⭐ 66 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/griffinwork40/agent-afk) · [官网](https://agentafk.com) · 个人维护

**可托管运行的编程 agent CLI：交接任务后自行完成并回报**

基于 Node 的本地 CLI，把编程 agent 以"循环即代码"的形式交付：用户提交任务后由 daemon 无头运行，agent 自行构建、验证并在终止时通过 Telegram 通知，输出包含工具调用、门控决策、子 agent 生命周期与成本的 append-only 追溯记录。提供 one-shot、REPL、daemon、Telegram 四种界面共享同一会话管理与记忆存储（热记忆 markdown + SQLite FTS5 事实档案）。模型可配置为 Anthropic、OpenAI 或 OpenAI 兼容的本地后端。Node 22/24/26 特定版本范围，pnpm 需手动批准 build 脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种界面（one-shot/REPL/daemon/Telegram）共享同一会话管理器与跨会话记忆
- afk trace 输出可读的运行回执，afk whatif 预测行为变更影响
- 模型槽位可重绑，local 槽指向 Ollama/LM Studio 等 OpenAI 兼容后端
- 本地优先：无遥测，状态全部存于 ~/.afk/

## 适用场景

- 长任务交给 daemon 无头运行，手机接收完成通知
- 审计 agent 运行记录中的每次工具调用与门控决策
- 将 Claude Code 或 Codex 的插件、技能、MCP 配置迁移到可编辑的 harness

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L51: - **Chat from your terminal** — `afk chat "..."` for one-shot, `afk` for a REPL with full tool access (Bash, file o
> L82: The model isn't the product -- the loop is. Agent AFK hands you the loop as code: prompts, gates, routing, skills, 
> L160: |`local`|*(empty — you configure)*|Point at Ollama, LM Studio, or any OpenAI-compatible shim via `AFK_MODEL_LOCAL`

## 星数曲线

```mermaid
xychart-beta
    title "griffinwork40/agent-afk 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-26", "2026-11-29"]
    y-axis "stars" 60 --> 67
    line [62, 63, 62, 61, 63, 64, 66, 66]
```

2026-10-27 62 → 2026-11-29 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `786d10b4c157` · [字段定义](../../DATASET.md)*
