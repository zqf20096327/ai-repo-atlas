# nodecode-ai/nodecode

⭐ 295 · Common Lisp · MIT · 推送 2026-12-02 · [GitHub](https://github.com/nodecode-ai/nodecode) · [官网](https://nodecode.ai) · 组织维护

**可自我改写的 Lisp 终端编码 Agent，供开发者使用**

运行于 SBCL Common Lisp 单进程的自我改写 Agent：模型唯一工具是在运行中的程序里 eval Lisp 表达式，定义即时生效、逐文件存为 git 提交，每次启动加载。支持热更新与代际回滚（generations/rollback），上下文自我编辑并逐字召回旧对话。以本地网关接入终端、浏览器、手机、Discord/Telegram/Slack bot 与 RPC 客户端。安装脚本分发，MIT 许可，使用用户自己的 provider key 计费。不提供沙箱，eval 以用户账户权限执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型通过 eval Lisp 在运行中的程序里自我改写并持久化定义
- cells 机制扩展聊天室、工具、MCP 服务器、定时任务与多会话协作
- 上下文自我编辑，旧对话逐字召回而非摘要重写
- 多客户端（终端/浏览器/手机/bot/RPC）共享同一运行实例

## 适用场景

- 在终端用自然语言让 Agent 写代码并自行补齐缺失工具
- 把 Agent 接入 Discord/Slack 聊天室协作
- 从 Claude Code/Codex 等既有 Agent 导入配置与记忆
- 多会话在同一任务上协作（team/board cell）

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L19: Nodecode is an agent that rewrites itself. It runs as one process in SBCL, a Common Lisp system, and shells attach 
> L118: Any provider that speaks one of four wire dialects: `openai-completions`, `openai-responses`, `anthropic` or `goog

## 星数曲线

```mermaid
xychart-beta
    title "nodecode-ai/nodecode 星数(近 21 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 139 --> 309
    line [153, 160, 166, 169, 172, 250, 267, 270, 272, 273, 275, 280, 284, 286, 287, 288, 289, 290, 292, 293, 295]
```

2026-10-29 153 → 2026-12-03 295（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2d77b5c1d36e` · [字段定义](../../DATASET.md)*
