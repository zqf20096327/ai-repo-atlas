# nodecode-ai/nodecode

⭐ 290 · Common Lisp · MIT · 推送 2026-11-28 · [GitHub](https://github.com/nodecode-ai/nodecode) · [官网](https://nodecode.ai) · 组织维护

**终端里的自改写 Lisp 编码 agent，可从其他 agent 导入配置**

以单个 SBCL 进程运行的 Common Lisp 编码 agent：模型唯一工具是在运行中的程序里求值 Lisp，定义即时生效并以 git 持久化，支持运行中热更新与 generation 回滚。一切扩展以 cell 为单位（bot、工具、技能、MCP 服务器等），本地网关让终端、浏览器、手机、Discord/Telegram/Slack bot 与 RPC 客户端共用同一实例。任意 openai/anthropic/google 协议的 provider 均可接入，也可通过 base_url 连本地服务。README 说明不带沙箱，建议在容器或 VM 中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型通过 eval 工具在运行中的 SBCL 进程里定义并保留 Lisp 代码
- cell 机制：nodecode add nc://NAME 安装 bot、工具、技能、MCP 服务器等扩展
- 本地网关统一服务终端、浏览器、手机、Discord/Telegram/Slack 与 RPC 客户端
- 首启可从 Claude Code、Codex 等 14 个已装 agent 导入密钥、记忆与技能

## 适用场景

- 在终端用自然语言驱动编码任务，agent 自行补写缺失工具
- 把 agent 接入 Discord/Telegram/Slack 频道协作
- 多个会话通过 team/board cell 在共享目录分工完成任务

## 场景标签

`编码 Agent` `聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Nodecode is an agent that rewrites itself. It runs as one process in SBCL, a Common Lisp system, and shells attach 
> L35: Then run `nodecode`. The first launch opens setup. If another coding agent lives on the machine (Claude Code, Codex
> L118: Any provider that speaks one of four wire dialects: `openai-completions`, `openai-responses`, `anthropic` or `goog

## 星数曲线

```mermaid
xychart-beta
    title "nodecode-ai/nodecode 星数(近 18 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 140 --> 303
    line [153, 160, 166, 169, 172, 250, 267, 270, 272, 273, 275, 280, 284, 286, 287, 288, 289, 290]
```

2026-10-29 153 → 2026-11-29 290（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ee1ac53fbb4d` · [字段定义](../../DATASET.md)*
