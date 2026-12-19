# emreocell/Praxi-Bot

⭐ 32 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/emreocell/Praxi-Bot) · [官网](https://emreocel.com/en/projects/praxi-bot/) · 个人维护

**本地优先的开源桌面 AI agent，代码级权限门控每次操作**

用 Rust/Tauri 构建的本地桌面 AI agent 平台：用户创建 bot，为其指定模型与权限等级，通过 Windows 桌面应用、bot CLI 或 Telegram 交互；bot 可读写文件、运行命令、驱动浏览器与桌面应用。核心机制是权限引擎由代码而非模型决定，写操作默认需审批，含出口门控与提示注入评测；守护进程仅监听 127.0.0.1，无遥测。当前为 alpha 阶段，桌面应用仅支持 Windows，macOS 桌面控制为 stub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 权限由代码强制执行：写操作默认逐次审批，金钱操作与危险命令永不放行
- 支持云 API、本地模型（Ollama/LM Studio）与已装编码 CLI，按 bot 选择
- MCP 工具输出按不可信数据处理，含出口门控与 CI 提示注入评测包
- 支持 cron/间隔/自然语言定时任务与多步工作流、加密备份

## 适用场景

- 让 bot 帮我操作电脑上的文件、浏览器和桌面应用
- 需要每次写操作都人工审批的本地 agent 环境
- 在 Telegram 上远程派发并审批定时自动化任务

## 场景标签

`GUI 自动化` `工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Praxi-Bot: a local-first, open-source AI agent that uses your computer, only as far as you allow
> L26: Praxi-Bot is an AI agent that runs on your own computer, not in someone else's cloud. You create *bots*, give each 
> L148: ## Supported engines, providers and channels

## 星数曲线

```mermaid
xychart-beta
    title "emreocell/Praxi-Bot 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1 --> 34
    line [3, 10, 16, 24, 26, 27, 26, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-21 3 → 2026-12-19 32（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1351deea59f2` · [字段定义](../../DATASET.md)*
