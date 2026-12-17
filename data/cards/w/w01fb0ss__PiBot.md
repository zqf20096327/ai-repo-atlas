# w01fb0ss/PiBot

⭐ 991 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/w01fb0ss/PiBot) · [官网](https://pibot.space) · 个人维护 · 中文 README

**本地优先的桌面 AI Bot 团队应用：批准制执行任务**

基于 Electron 的桌面应用，在本机运行一组具名 Bot：可创建不同角色与模型的 Bot，直接对话或拉群协作，协调者规划并分发步骤、汇总结果。安全机制包括沙盒执行、统一策略引擎审计每次工具调用、变更清单审批、macOS 自动检查点回滚；通过端到端加密的 Android 应用远程批准。支持 MCP 服务器、技能、知识库连接与定时/触发式任务，Apache-2.0、无遥测。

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

- Claude Code、Codex、Cursor、OpenCode、Antigravity 可作为 Bot 加入群聊
- 每次工具调用经统一策略引擎，命令在沙盒运行并写入审计日志
- Android 应用端到端加密连接，手机上远程批准执行步骤
- 本地模型经 Ollama 接入，聊天/文件/密钥留在本地

## 适用场景

- 让一组 AI Bot 在指定文件夹里规划并执行开发任务
- 外出时用手机批准电脑上 Bot 的风险操作
- 通过 MCP 与知识库把 Bot 接入现有工具链

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12: - **Bring your coding agents.** Claude Code, Codex, Cursor, OpenCode and Antigravity join as Bots
> L28: Pi Bot is a desktop app in which a team of named Bots works on your own computer. You chat with a
> L53: - **Models.** Local models through Ollama, OpenRouter, your own API keys, and supported

## 星数曲线

```mermaid
xychart-beta
    title "w01fb0ss/PiBot 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 64 --> 1075
    line [148, 362, 506, 592, 654, 676, 713, 741, 765, 796, 824, 847, 858, 862, 877, 937, 953, 960, 965, 971, 976, 991]
```

2026-11-22 148 → 2026-12-17 991（+843）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `a23e8df14dbb` · [字段定义](../../DATASET.md)*
