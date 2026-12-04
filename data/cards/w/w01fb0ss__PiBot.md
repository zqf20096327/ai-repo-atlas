# w01fb0ss/PiBot

⭐ 824 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/w01fb0ss/PiBot) · [官网](https://pibot.space) · 个人维护 · 中文 README

**桌面端本地优先的多 Bot 协作 AI agent 团队应用**

Electron 桌面应用：在用户自己的电脑上运行一组命名的 Bot，可单聊或群聊，Bot 能规划、执行命令、编辑文件、浏览网页并协作传递任务，风险步骤需用户审批。数据（聊天、文件、记忆、密钥）留在本地。支持按话题选择模型（含 Ollama 本地模型、OpenRouter、自有 API key）、MCP 连接、定时/触发式任务，提供 macOS/Windows/Linux 桌面端与 Android 应用，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 Bot 群聊与任务分配，协调者规划并由用户确认后执行
- 统一策略引擎审批每次工具调用，命令在沙箱中运行并写入审计日志
- 本地模型经 Ollama 接入，支持 OpenRouter 与自有 API key
- 工作目录内变更可审查，macOS 支持自动检查点恢复

## 适用场景

- 让多个 Bot 在本地协作完成编码、研究、写作等任务
- 定时或文件夹触发的自动化例行任务
- 通过 MCP 与本地文档知识库扩展 Bot 能力
- 在桌面与 Android 之间跟进任务进度和审批

## 场景标签

`多智能体` `编码 Agent` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L21: Pi Bot is a desktop app in which a team of named Bots works on your own computer. You chat with a
> L61: - **Models.** Local models through Ollama, OpenRouter, your own API keys, and supported

## 星数曲线

```mermaid
xychart-beta
    title "w01fb0ss/PiBot 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 81 --> 891
    line [148, 362, 506, 592, 654, 676, 713, 741, 765, 796, 824]
```

2026-11-22 148 → 2026-12-04 824（+676）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d68631095639` · [字段定义](../../DATASET.md)*
