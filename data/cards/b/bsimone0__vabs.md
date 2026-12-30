# bsimone0/vabs

⭐ 16 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/bsimone0/vabs) · 个人维护

**终端 AI 编码助手：免费模型干杂活，省 Claude 配额**

V.A.B.S 是运行于终端的编码与电脑管理助手，默认把日常任务发给免费层模型（Gemini、Groq、OpenRouter），可选接入 Claude Code 处理高难度任务，并自动在免费模型与 Claude 之间路由以降低配额消耗。它读取与编辑文件、在用户许可下执行命令（Linux 上经 bubblewrap 沙箱隔离）、支持手机 Web 访问、离线语音、定时任务与项目记忆。私有性方面过滤 API 密钥与敏感文件（.agentignore）。平台支持 Linux/macOS/Windows，但官方仅称 Linux x86_64 经过完整实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免费层模型轮换：配额耗尽自动切换到下一供应商，FreeGuard 校验免费规则
- 可选 Claude Code 集成：作为规划者，仅接收必要任务，最小模型分级（Haiku→Sonnet→Opus）
- Linux 下命令经 bubblewrap 沙箱隔离，变更可撤销，密钥不发送给模型
- 可选 Ollama 本地模型，按 RAM/GPU 推荐适配模型

## 适用场景

- 在终端里完成日常编码任务而不消耗 Claude 订阅额度
- 用免费 API 或本地模型搭建隐私优先的编码助手
- 通过手机（Tailscale）远程访问 PC 上的 AI 助手
- 用语音命令与定时任务自动化电脑操作

## 场景标签

`编码 Agent` `AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: V.A.B.S is a terminal-based assistant for coding and managing your PC. It sends everyday work to **free-tier AI
> L7: harder coding tasks, so your Claude plan is spent where it matters. It reads and edits files, runs commands with you
> L45: - Developers who work in the terminal and want an AI coding agent there.

## 星数曲线

```mermaid
xychart-beta
    title "bsimone0/vabs 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-30"]
    y-axis "stars" 4 --> 17
    line [5, 8, 9, 11, 13, 15, 16, 16]
```

2026-12-14 5 → 2026-12-30 16（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `933958fe02b6` · [字段定义](../../DATASET.md)*
