# griffinwork40/agent-afk

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/griffinwork40/agent-afk) · [官网](https://agentafk.com) · 个人维护

**可无人值守运行并回传完成回执的编码 agent CLI**

基于 Node 的开源命令行 agent 框架：启动任务后由 daemon 无头运行，自动构建功能并验证自身产出，可通过 Telegram 通知用户，运行记录以只读回执形式展示工具调用、决策与成本。提供 REPL、one-shot、daemon、Telegram 四种表面共享同一会话与记忆存储，内置跨会话记忆（Markdown 热记忆 + SQLite/FTS5 事实归档）、子 agent 编排与并行多 agent 工作流。状态存于 ~/.afk/，本地无遥测；支持 Claude Code/Codex 凭据与插件迁移。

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

- daemon 无头运行 + Telegram 通知，任务完成后回执每步操作与决策
- 跨会话记忆：热记忆（≤1,500 token 注入）与 FTS5 全文可检索事实归档
- 内置编排器（/mint、/diagnose、/research 等）与并行多 agent 竞争工作流（afk farm）
- 支持任意模型提供商及本地模型（Ollama/LM Studio/OpenAI 兼容端点）

## 适用场景

- 下班前把功能开发任务交给 daemon，完成后手机收到通知并审阅回执
- 通过 Telegram 在手机上与 agent 会话执行任务
- 用并行多 agent 在不同方案中跑测试打分并选出胜出实现
- 在团队项目中沉淀偏好、约定与决策记忆供后续会话复用

## 场景标签

`编码 Agent` `Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L47: - **Chat from your terminal** — `afk chat "..."` for one-shot, `afk` for an interactive REPL with full tool access 
> L51: - **Built-in orchestrators** — `/mint`, `/diagnose`, `/spec`, `/research`, `/ship`, `/review` dispatch subagent wav

## 星数曲线

```mermaid
xychart-beta
    title "griffinwork40/agent-afk 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 60 --> 69
    line [61, 63, 64, 66, 67, 68, 68]
```

2026-11-07 61 → 2026-12-07 68（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6f53771058fb` · [字段定义](../../DATASET.md)*
