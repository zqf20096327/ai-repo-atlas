# andreilungeanu/codex-delegate-mcp

⭐ 10 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/andreilungeanu/codex-delegate-mcp) · 个人维护

**让编程 agent 通过 MCP 把任务委托给 Codex CLI 的桥接服务**

一个 MCP 服务器与插件，将 OpenAI Codex CLI 接入 Claude Code、Cursor、Copilot 等宿主：agent 可向 Codex 征求第二意见、并行询问多个模型比较分歧，或以 ask/plan/review 三种模式把计划、代码修改与审查交给 Codex 执行，返回含状态、文件变更与线程 ID 的紧凑 JSON。复用宿主已登录的 Codex 账户（订阅或 API key），支持 MCP Tasks 后台运行与 resumeThreadId 续线程。依赖 Node.js 20+ 与已登录的 Codex CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ask/plan/review 三种委托模式，返回含状态与文件变更的 JSON 结果
- 支持 MCP Tasks 后台运行，多模型并行提问并比较分歧
- 配套 Grok Delegate / Antigravity Delegate 可把 Gemini、Grok 等拉入同一会话
- 一条命令安装为 Claude Code/Cursor/Copilot CLI 等宿主的插件

## 适用场景

- 在 Claude Code 里让 Codex 对方案给出第二意见
- 把异步迁移等改造任务委托给 Codex 执行并回看 diff
- 同一问题发给多个模型并让 agent 汇总分歧

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: Codex Delegate is the MCP bridge to the **OpenAI Codex CLI**. From Claude Code, Cursor, Copilot or any MCP client, 
> L49: - 🤝 **One-command install** — Claude Code, Google Antigravity, GitHub Copilot CLI, Cursor and VS Code take it as a 

## 星数曲线

```mermaid
xychart-beta
    title "andreilungeanu/codex-delegate-mcp 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `e148693f0807` · [字段定义](../../DATASET.md)*
