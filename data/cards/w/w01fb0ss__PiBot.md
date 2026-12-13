# w01fb0ss/PiBot

⭐ 960 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/w01fb0ss/PiBot) · [官网](https://pibot.space) · 个人维护 · 中文 README

**本地优先的多 AI Bot 桌面应用：分派任务、风险步骤需手机或本机确认**

基于 Electron 的桌面应用，用户可与多个具名 Bot 单聊或群聊，Bot 在指定工作文件夹内规划、运行命令、编辑文件并互相交接，群聊由协调者拆分与汇总步骤。安全机制：命令在沙箱运行，所有工具调用经统一策略引擎，变更清单可审查，macOS 支持自动检查点回滚，操作写入审计日志；Android 应用经端到端加密连接远程审批。模型可走 Ollama 本地模型、OpenRouter 或自有 API key，聊天/文件/密钥留在本地，无遥测。安装方式为官网下载安装包，或 Node/pnpm 从源码构建。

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

- 群聊多 Bot 协作，协调者规划分工、成员执行后汇总
- 命令沙箱运行 + 统一策略引擎审批 + macOS 自动检查点回滚
- Android 应用端到端加密远程审批，iOS 处于公开测试
- 支持 Ollama 本地模型、OpenRouter 与自有 API key，无遥测

## 适用场景

- 让多个 AI Bot 协作完成编码、写作等本地文件任务
- 高风险操作执行前在本机或手机上逐项确认
- 在本地模型下离线运行 AI 助手团队

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L28: Pi Bot is a desktop app in which a team of named Bots works on your own computer. You chat with a
> L12: - **Bring your coding agents.** Claude Code, Codex, Cursor, OpenCode and Antigravity join as Bots

## 星数曲线

```mermaid
xychart-beta
    title "w01fb0ss/PiBot 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 67 --> 1041
    line [148, 362, 506, 592, 654, 676, 713, 741, 765, 796, 824, 847, 858, 862, 877, 937, 953, 960]
```

2026-11-22 148 → 2026-12-13 960（+812）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e3bfcf426c35` · [字段定义](../../DATASET.md)*
