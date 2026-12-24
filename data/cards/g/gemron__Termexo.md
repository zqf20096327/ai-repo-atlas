# gemron/Termexo

⭐ 130 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 组织维护 · 中文 README

**给编程 agent 用户提供的本地终端工作台，集中管理多个 agent 会话**

基于 Tauri 2 与 Angular 的本地终端工作台，为每个编程 agent 提供独立终端：支持会话交接（handoff）、原生会话恢复、浮动状态 HUD、任务看板，以及通过 MCP 让一个 agent 控制另一个 agent 的终端。可通过自建 relay 或受信 LAN/VPN 从手机重连同一终端，配套 Fleet 应用做多机任务路由。桌面安装包覆盖三大系统，也可经 npx 运行；不含模型订阅，需自行安装 agent CLI 与模型访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 8 种 agent CLI 自动连接 MCP（Claude Code、Codex、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI）
- 本地 MCP 服务器让 AI 列出/操作工作区终端并创建任务，默认关闭且仅限本机
- 自建 HTTPS relay 从手机重连终端，会话帧使用 AES-256-GCM 加密
- Termexo Fleet 伴随应用做多机任务路由、子代理隔离 Git worktree 与限流转移

## 适用场景

- 在同一界面并排运行实现与代码审查等多个 agent 终端
- 把进行中的会话交接给另一个 agent 并保留上下文
- 开发机长时间跑任务时用手机回复审批和指令
- 按任务难度把工作路由到不同机器与模型账户

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A local terminal workbench for your coding agents.
> L25: Let Claude Code implement a change while Codex reviews the diff beside it. Termexo gives each agent a terminal in y
> L91: 1. Open **Settings → AI control (MCP)**. Enable the local server, keep automatic connection checked, and allow term

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 49 --> 138
    line [56, 58, 59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 130, 131, 130]
```

2026-11-25 56 → 2026-12-24 130（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `583b5a621bed` · [字段定义](../../DATASET.md)*
