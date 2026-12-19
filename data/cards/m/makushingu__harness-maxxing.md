# makushingu/harness-maxxing

⭐ 445 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/makushingu/harness-maxxing) · [官网](https://harness-maxxing.com) · 组织维护

**自托管的 Claude Code Web 控制室：持久会话、记忆与定时任务**

部署在自有服务器上的 Web 控制台，为 Claude Code 等编码代理提供持久会话管理：按项目和主题组织多个会话，附带分级记忆文件（CLAUDE.md/memory.md）、定时任务、带预算的 Agent 角色、Telegram 网关与服务器端语音转写。通过 curl 一条命令安装，支持 Ubuntu/Debian/Fedora/Arch、macOS 与 WSL2。运行官方 Claude Code CLI，需用户自有 Claude 订阅或 Anthropic API key；默认以完全权限运行会话，文档建议使用专用服务器。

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

- 项目→主题→持久会话的会话管理，含消息队列与计划模式
- CLAUDE.md + memory.md 三级记忆，随附 skills 自动维护
- 定时任务、webhook、Agent 角色与每日预算，可经 Telegram 审批
- 多引擎适配：Claude Code/Codex/OpenCode 等，附能力矩阵

## 适用场景

- 在服务器上长期运行 Claude Code，手机或 Telegram 接续会话
- 给 Agent 配置定时任务与 webhook 自动化流程
- 用服务器端 Whisper 私有转写语音消息

## 场景标签

`编码 Agent` `语音识别` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: **A self-hosted control room for your AI agents** (Claude Code, Codex, OpenCode, Maxxing Code...). Many persistent
> L42: - **Your server, your account.** It runs the official Claude Code CLI with your own Claude subscription or API key;
> L104: - **Engines** - one coding agent runs the whole of Harness: Claude Code by default, Maxxing Code (beta), Codex, Op

## 星数曲线

```mermaid
xychart-beta
    title "makushingu/harness-maxxing 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 255 --> 462
    line [272, 277, 283, 286, 290, 295, 298, 299, 301, 303, 311, 313, 314, 315, 316, 319, 320, 336, 360, 381, 405, 422, 439, 445]
```

2026-11-20 272 → 2026-12-19 445（+173）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6ca4d526e8e8` · [字段定义](../../DATASET.md)*
