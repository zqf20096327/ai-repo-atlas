# w01fb0ss/PiBot

⭐ 953 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/w01fb0ss/PiBot) · [官网](https://pibot.space) · 个人维护

**本地优先的桌面 AI Bot 团队应用：分组协作、批准后再执行**

Pi Bot 是一款 Electron 桌面应用，用户在个人电脑上组建多个具名 Bot（开发者/研究员/写手等角色），可直接对话或放入群组由协调者拆解任务；Bot 在指定工作目录内规划、执行命令、编辑文件，每次工具调用经统一策略引擎并在沙箱中运行，风险步骤需用户批准，macOS 支持检查点回滚。通过 Android 应用端到端加密连接远程批准。聊天、文件、密钥留在本地，无遥测，Apache-2.0 许可。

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

- 多个 Bot 群组协作：协调者规划任务并分发、汇总结果，执行前需用户确认
- 统一策略引擎与沙箱（@anthropic-ai/sandbox-runtime），操作写入审计日志
- Claude Code、Codex、Cursor、OpenCode、Antigravity 可作为 Bot 加入
- Android 应用端到端加密连接，手机远程批准执行步骤

## 适用场景

- 让多个 AI Bot 在本地文件夹协作完成编码/研究/写作任务
- 高风险命令执行前在手机上远程批准
- 接入 MCP 服务器、技能与知识库扩展 Bot 能力
- 配置定时、文件夹触发或连接触发的例行任务

## 场景标签

`多智能体` `编码 Agent` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L28: Pi Bot is a desktop app in which a team of named Bots works on your own computer. You chat with a
> L30: commands, edit files and hand work to each other, while every risky step waits for your approval.
> L42: - **Bots and roles.** Create Bots with a name, a role (developer, researcher, writer, translator,

## 星数曲线

```mermaid
xychart-beta
    title "w01fb0ss/PiBot 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 68 --> 1033
    line [148, 362, 506, 592, 654, 676, 713, 741, 765, 796, 824, 847, 858, 862, 877, 937, 953]
```

2026-11-22 148 → 2026-12-12 953（+805）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `941e98816769` · [字段定义](../../DATASET.md)*
