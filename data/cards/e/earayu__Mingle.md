# earayu/Mingle

⭐ 260 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/earayu/Mingle) · [官网](https://mingle.build/) · 个人维护 · 中文 README

**把已有的编程 agent 接入聊天应用，本地运行的桥接器**

在用户自己电脑上创建具名、有角色和记忆目录的 agent，由已订阅的编程 agent（harness）驱动，以 bot 身份进入微信、飞书、Slack、Telegram 等聊天应用，支持 @-mention 下发任务、线程回复、并行任务与跨应用共享 MEMORY.md 记忆。数据不经 Mingle 服务器，控制台与 API 仅监听 127.0.0.1；凭据存于系统密钥服务。README 注明项目处于早期开发，核心路径已在 Claude Code、Codex、OpenCode、Kimi Code 上端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个 agent 同时驻留多个聊天应用并共享同一份 MEMORY.md 记忆
- 复用已有的 harness 与订阅，Mingle 不新增模型与计费
- 本地运行，无账号，聊天数据不经过 Mingle 服务器
- 提供桌面应用（macOS 已签名公证）与 Node.js/pnpm 源码运行方式

## 适用场景

- 在微信群、飞书工作群里 @ bot 分派编程任务
- 让同一个 agent 跨 Slack 与 Telegram 传递消息和上下文
- 在桌面端 Chat 标签页直接与 agent 对话

## 场景标签

`编码 Agent` `聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: Create an agent on your own computer: it has a name, a role, a memory and a home directory, and a coding agent you 
> L32: |**Harnesses**|Claude Code, Codex, Cursor, OpenCode, Kimi Code, Grok Build, Qwen Code, Qoder, CodeBuddy Code, DeepS

## 星数曲线

```mermaid
xychart-beta
    title "earayu/Mingle 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 203 --> 265
    line [208, 214, 215, 219, 222, 225, 228, 230, 231, 232, 233, 234, 233, 234, 235, 238, 240, 257, 260]
```

2026-12-02 208 → 2027-01-01 260（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `2b6a335d98ca` · [字段定义](../../DATASET.md)*
