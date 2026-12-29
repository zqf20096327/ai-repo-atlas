# pibotspace/PiBot

⭐ 1,067 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/pibotspace/PiBot) · [官网](https://pibot.space) · 组织维护

**本机运行的 AI Bot 团队桌面应用：分派任务且高危操作需批准**

Electron 桌面应用，用户与多个具名 Bot 单聊或群聊，Bot 在指定工作目录内规划、执行命令、编辑文件并相互交接。关键机制：所有工具调用经统一策略引擎、命令在沙箱运行、改动清单可审查（macOS 支持检查点回滚）、审计日志记录；Android 端经端到端加密连接远程批准。模型可走 Ollama 本地模型、OpenRouter 或自带 API key，聊天与文件留在本地。支持 macOS 13+、Windows 10/11、64 位 Linux。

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

- Bot 群聊协作：协调者规划分工、成员执行并汇总结果
- 每个工具调用经统一策略引擎，命令沙箱化并写审计日志
- Claude Code、Codex、Cursor、OpenCode、Antigravity 可作为 Bot 接入
- 本地模型经 Ollama 运行，无遥测，Apache-2.0

## 适用场景

- 在本机上让多个 AI Bot 分工完成开发/研究/写作任务
- 通过手机远程批准 Bot 的高危操作步骤
- 用沙箱与审计日志约束 Bot 的命令执行与外发行为

## 场景标签

`多智能体` `编码 Agent` `浏览器自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L28: Pi Bot is a desktop app in which a team of named Bots works on your own computer. You chat with a
> L56: - **Models.** Local models through Ollama, OpenRouter, your own API keys, and supported
> L62: Pi Bot runs on macOS 13 Ventura or later, Windows 10 / 11 and 64-bit Linux. It has no telemetry,

## 星数曲线

```mermaid
xychart-beta
    title "pibotspace/PiBot 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1006 --> 1072
    line [1011, 1019, 1024, 1025, 1027, 1032, 1042, 1051, 1062, 1066, 1067, 1067]
```

2026-12-18 1,011 → 2026-12-29 1,067（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6f0237455a22` · [字段定义](../../DATASET.md)*
