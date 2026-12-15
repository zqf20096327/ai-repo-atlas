# joexk1/JoeBro

⭐ 110 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/joexk1/JoeBro) · [官网](https://joebro.pages.dev) · 个人维护

**本地优先的 Mac 工作台：统一管理 Claude Code 等 agent 与自选模型**

面向 macOS 的开源本地优先工作台，将 Claude Code、Codex、OpenCode 会话、自定义 API 模型与本地模型（Ollama、LM Studio）汇集在单一窗口，提供跨 agent 共享记忆（经 MCP 读写）、Night Shift 夜间排队任务（各任务在独立 git 分支/worktree 运行并生成 diff 审查卡）、工具/技能/MCP 服务器统一池、深研报告与工作区编辑器。数据存于本地 SQLite，无账号无遥测，Cloak Mode 默认在请求离开前遮蔽密钥与敏感信息。需 macOS 26 及 Apple Silicon，后端为 Python 标准库随应用捆绑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude Code、Codex、OpenCode 会话以实时聊天形式呈现在侧栏，可在中途回消息与点击应答
- 多 agent 共享记忆库，经 MCP 读写并记录写入者与模型
- Night Shift 夜间任务在独立 git 分支运行，早晨输出 diff 与测试结果审查卡
- 本地 SQLite 存储与 Cloak Mode 请求前敏感信息遮蔽

## 适用场景

- 在统一界面管理多个编码 agent 的会话与审批
- 让本地模型与 API 模型在同一聊天池中切换使用
- 夜间排队编码任务，早晨审查 diff 后决定合入
- iPhone 上查看运行中 agent 并远程批准操作

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L16: JoeBro is a free, open-source, local-first Mac workspace for your AI agents. Your files, your chats, your memory an
> L18: Inside it: Claude Code, Codex and OpenCode sessions, your own API keys and local models (Ollama, LM Studio) as agen
> L156: There is nothing to set up. The backend is plain Python standard library, bundled in the app and started when JoeB

## 星数曲线

```mermaid
xychart-beta
    title "joexk1/JoeBro 星数(近 11 点)"
    x-axis ["2026-11-16", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-15"]
    y-axis "stars" 93 --> 111
    line [94, 96, 98, 101, 102, 105, 106, 107, 108, 110, 110]
```

2026-11-16 94 → 2026-12-15 110（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a2e59b095420` · [字段定义](../../DATASET.md)*
