# makushingu/harness-maxxing

⭐ 439 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/makushingu/harness-maxxing) · [官网](https://harness-maxxing.com) · 组织维护

**自托管的 Claude Code 等编码 Agent 控制台：会话、记忆、定时任务**

部署在自己服务器上的 Web 控制台，管理多个编码 Agent（默认 Claude Code，另支持 Codex、OpenCode 等引擎）的持久会话：按项目/主题组织对话、自动加载 CLAUDE.md 与 memory.md、定时任务、webhook、Telegram 网关与本地 Whisper 语音转写。用官方 CLI 配用户自己的订阅或 API key，凭据留在服务器。需 2 vCPU/4 GB RAM 的 VPS 与 Claude 订阅，AGPL-3.0 许可，一条 curl 脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎接入：Claude Code 默认，另接 Codex/OpenCode/Kimi Code 等，带能力矩阵与限额自动切换
- 按项目/主题的持久会话与自动维护的记忆文件（CLAUDE.md + memory.md）
- 内置 Telegram 网关、本地 Whisper 语音转写、定时任务与 webhook 通知流
- 可编排 Agent 角色（预算、触发器、审批）与 2-6 个 Agent 的群组对话

## 适用场景

- 在服务器上长期运行 Claude Code 会话，手机/Telegram 随时接续
- 为不同项目配置带记忆和预算的常驻 Agent 角色
- 用定时任务和 webhook 让 Agent 在无人值守时自动干活
- 把多台服务器的站点/数据库/域名纳入同一管理界面

## 场景标签

`编码 Agent` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L21: **A self-hosted control room for your AI agents** (Claude Code, Codex, OpenCode, Maxxing Code...). Many persistent
> L104: - **Engines** - one coding agent runs the whole of Harness: Claude Code by default, Maxxing Code (beta), Codex, Op
> L106:  does, what it cannot do is greyed and refused with the reason; Harness runs each engine as it is and declares wha

## 星数曲线

```mermaid
xychart-beta
    title "makushingu/harness-maxxing 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 251 --> 456
    line [268, 272, 277, 283, 286, 290, 295, 298, 299, 301, 303, 311, 313, 314, 315, 316, 319, 320, 336, 360, 381, 405, 422, 439]
```

2026-11-19 268 → 2026-12-18 439（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c5dd8e5fbb8d` · [字段定义](../../DATASET.md)*
