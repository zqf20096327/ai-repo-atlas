# gemron/Termexo

⭐ 131 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 个人维护 · 中文 README

**为多种编码 Agent 提供本地终端工作台的桌面应用**

基于 Tauri 2 与 Angular 22 构建的本地终端工作台，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 八种编码 Agent 提供并列终端、会话恢复与切换管理。支持通过本地 MCP 服务让一个 Agent 控制另一个 Agent 的终端与任务、Handoff 会话交接、浮动 HUD 状态提示，以及经自建 relay/可信 LAN/VPN 从手机重新连接终端。附带的 Fleet 应用可在多机之间按任务难度路由任务。MIT 许可，不含模型订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持八种编码 Agent CLI 的并列终端管理与会话恢复
- 本地 MCP 服务器支持用自然语言让 AI 控制工作台与终端
- Handoff 机制可在 Agent 之间传递会话上下文
- 通过自托管 relay、LAN 或 VPN 从手机重连终端

## 适用场景

- 在同一工作台并排运行多个编码 Agent 进行实现与审查
- 从手机查看任务进度并回复 Agent 的审批请求
- 在多台机器之间按难度分配 Agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4b02bcafd7ca` · [字段定义](../../DATASET.md)*
