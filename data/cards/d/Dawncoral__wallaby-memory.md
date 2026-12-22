# Dawncoral/wallaby-memory

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Dawncoral/wallaby-memory) · 个人维护 · 中文 README

**为 AI 编码代理建立基于 Markdown 文件的长期记忆系统**

通过一条 init 命令为编码代理搭建文件化长期记忆：生成 MEMORY.md（事实/决策/规则）、NOW.md（进行中工作）、INDEX.md（项目地图），将 Memory MCP 服务器写入 Claude Code、Cursor、VS Code、Codex、Gemini CLI 等 13+ 客户端的项目级配置。附零依赖治理 CLI，提供 doctor 健康检查、weekly reconcile 审计、变更传导（route/verify）、前提检查与矛盾历史。健康检查离线运行，无需模型与 API key；README 报告 LongMemEval-S 上 96.0% 的自测成绩。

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

- 一条 uvx/npx init 命令同时创建记忆文件、MCP 服务器与各客户端项目配置
- doctor/reconcile 等检查离线运行，无模型、无 API key、无网络
- 信任建立模式：前两周新记忆先提议、经批准后写入
- 治理 CLI 提供变更传导、前提检查、追加式矛盾历史与影响回执

## 适用场景

- 让编码代理跨会话记住项目决策、规则与当前进度
- 多客户端（Claude Code + Cursor 等）共用一套统一记忆源
- 用 agent 可执行检查替代口头交接，管理记忆文件的漂移与过期

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **AI remembers, you find.** Long-term memory for your coding agent in plain Markdown files, and a map of the project
> L17: - **One server in every client the project uses**: Claude Code, Cursor, VS Code, Codex, Gemini CLI and eight more, 
> L18: - **Checks that need no model**: `doctor`, the health check and the weekly reconcile run offline, with no API key.

## 星数曲线

```mermaid
xychart-beta
    title "Dawncoral/wallaby-memory 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-17", "2026-12-22"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-12 14 → 2026-12-22 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `021939b1b8d8` · [字段定义](../../DATASET.md)*
