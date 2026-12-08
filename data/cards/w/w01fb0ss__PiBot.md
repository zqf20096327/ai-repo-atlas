# w01fb0ss/PiBot

⭐ 877 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/w01fb0ss/PiBot) · [官网](https://pibot.space) · 个人维护

**本地优先的桌面 AI Bot 团队：代办任务、风险步骤需批准**

Pi Bot 是运行在用户自己电脑（macOS/Windows/Linux）上的桌面应用：用户与具名 Bot 直接或群聊协作，Bot 在指定工作目录内规划、运行命令、编辑文件并互相交接；每次工具调用经过统一策略引擎，命令在沙箱中执行，风险步骤等待用户批准并写入审计日志。聊天、文件、密钥保存在本地，无遥测。可接入 Claude Code、Codex 等编码代理作为 Bot，并支持 Android 应用远程批准。Apache-2.0，提供安装包与源码构建两条路径。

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

- 命令沙箱执行 + 单一策略引擎审批 + 审计日志
- Android 端到端加密连接，手机上批准执行步骤
- macOS 自动检查点回滚变更
- 群聊协作：协调者规划并分配步骤给成员 Bot

## 适用场景

- 在本地电脑上让多个 AI Bot 协作完成开发/写作任务
- 从手机远程批准 Bot 的风险操作
- 把 Claude Code、Codex 等编码代理拉进群聊协同

## 场景标签

`多智能体` `编码 Agent` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L28: Pi Bot is a desktop app in which a team of named Bots works on your own computer. You chat with a
> L42: - **Bots and roles.** Create Bots with a name, a role (developer, researcher, writer, translator,
> L53: - **Models.** Local models through Ollama, OpenRouter, your own API keys, and supported

## 星数曲线

```mermaid
xychart-beta
    title "w01fb0ss/PiBot 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 77 --> 933
    line [148, 362, 506, 592, 654, 676, 713, 741, 765, 796, 824, 847, 858, 862, 862]
```

2026-11-22 148 → 2026-12-08 862（+714）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d25db6450bab` · [字段定义](../../DATASET.md)*
