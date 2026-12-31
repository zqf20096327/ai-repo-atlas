# gemron/Termexo

⭐ 131 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 个人维护 · 中文 README

**本地优先的多编码 Agent 工作台：一人管理多个 CLI 终端**

基于 Tauri 2 与 Angular 22 的桌面工作台，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 等编码 Agent 各提供一个项目内终端，提供跨项目的全局工作中心、跨 Agent 项目记忆、会话交接、GitHub Issue 跟踪与手机远程队列。不包含模型订阅，需自行安装并配置 Agent CLI 与模型访问。MIT 许可，无需账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 全局 AI 工作中心（Ctrl+ShiftK）汇总各工作区待输入、审批与失败状态
- 本地 MCP 服务器让一个 Agent 用自然语言操作另一个 Agent 的终端
- 会话交接：在可用上下文中把对话交给另一个 CLI 与模型
- 手机经自托管中继/可信 LAN/VPN 回连，排队非交互检查

## 适用场景

- 一人同时用多个编码 Agent 分工实现、测试与代码评审
- 在手机上查看进度、回复审批并下发指令
- 在多个 Agent 之间保存并传递项目决策上下文

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L25: One developer, multiple AI agents, shipping continuously from anywhere. Let Claude Code implement a change while Co
> L102: MCP connects AI to Termexo. **Ask in everyday language; no tool names or code required.** Install and sign in to t
> L71: 1. **Download the latest stable release**. Choose Windows EXE/MSI, the Mac DMG for Apple Silicon (`aarch64`) or Int

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 52 --> 138
    line [59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 130, 131, 130, 131, 131]
```

2026-12-01 59 → 2026-12-31 131（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `40cc4233ba81` · [字段定义](../../DATASET.md)*
