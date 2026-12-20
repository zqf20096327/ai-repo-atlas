# pibotspace/PiBot

⭐ 1,024 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/pibotspace/PiBot) · [官网](https://pibot.space) · 组织维护 · 中文 README

**本地运行的 AI Bot 团队桌面应用，敏感操作需用户批准**

Pi Bot 是一个 Electron 桌面应用，用户可创建多个具名 Bot（开发者、研究者、写手等角色），支持单聊与群聊协作，Bot 在指定文件夹内规划、执行命令、编辑文件并互相交接任务。每次工具调用经过统一策略引擎，命令在沙箱中运行，风险步骤需用户批准，并写入审计日志；macOS 支持自动检查点回滚。本地模型经 Ollama 接入，也可用 OpenRouter 或自有 API key。提供 Android 应用与 TestFlight iOS beta，可从手机远程批准操作。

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

- Bot 群聊协作：协调者规划分工并汇总结果，执行前需确认计划
- 统一策略引擎与沙箱执行，命令、审批与外发内容写入审计日志
- Claude Code、Codex、Cursor、OpenCode、Antigravity 可作为 Bot 接入
- 支持 MCP 服务器、知识库、定时/文件夹触发任务，Apache-2.0 且无遥测

## 适用场景

- 让多个 AI Bot 在本机协作完成编码、调研、写作任务
- 通过手机远程批准 Bot 的风险操作并收取结果
- 以沙箱和审批策略管控 AI 对本机文件的改动

## 场景标签

`多智能体` `浏览器自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Tell Pi what you need. A team of AI Bots plans it and does it on your own computer, and every
> L28: Pi Bot is a desktop app in which a team of named Bots works on your own computer. You chat with a
> L30: commands, edit files and hand work to each other, while every risky step waits for your approval.

## 星数曲线

```mermaid
xychart-beta
    title "pibotspace/PiBot 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1010 --> 1025
    line [1011, 1019, 1024]
```

2026-12-18 1,011 → 2026-12-20 1,024（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5ab40f40fb93` · [字段定义](../../DATASET.md)*
