# pibotspace/PiBot

⭐ 1,066 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/pibotspace/PiBot) · [官网](https://pibot.space) · 组织维护 · 中文 README

**本地优先的桌面 AI Bot 团队应用，风险操作需手机或桌面确认**

Electron 桌面应用：在用户自己的电脑上运行一组命名 Bot（开发者、研究员、写手等角色），支持直聊与群聊协作、共享工作文件夹、计划执行命令与编辑文件。每个工具调用经统一策略引擎并写入审计日志，命令在沙箱运行，macOS 支持检查点回滚。模型可通过 Ollama 本地模型、OpenRouter 或自有 API key 接入，聊天与文件留在本地。提供 Android/iOS 客户端远程审批，Apache-2.0，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群聊协作：coordinator 规划、分发步骤并汇总结果，执行前需用户确认
- 每个工具调用过统一策略引擎，命令沙箱运行并记录审计日志
- Claude Code、Codex、Cursor、OpenCode、Antigravity 可作为 Bot 接入
- 本地模型经 Ollama 接入，支持自托管 relay 与 ACP 编辑器接入

## 适用场景

- 在本地电脑上让多个 AI Bot 分工完成开发、写作、翻译任务
- 手机远程审批电脑上 Bot 的敏感操作
- 接入 MCP 服务器、技能与知识库扩展 Bot 能力
- 设置定时、文件夹触发等自动化例程任务

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L28: Pi Bot is a desktop app in which a team of named Bots works on your own computer. You chat with a
> L30: commands, edit files and hand work to each other, while every risky step waits for your approval.
> L42: - **Bots and roles.** Create Bots with a name, a role (developer, researcher, writer, translator,

## 星数曲线

```mermaid
xychart-beta
    title "pibotspace/PiBot 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1006 --> 1071
    line [1011, 1019, 1024, 1025, 1027, 1032, 1042, 1051, 1062, 1066]
```

2026-12-18 1,011 → 2026-12-27 1,066（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4c171e5de0d4` · [字段定义](../../DATASET.md)*
