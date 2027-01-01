# AadiXC0DE/graphe

⭐ 10 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/AadiXC0DE/graphe) · [官网](https://usegraphe.com) · 个人维护

**开源桌面应用：一个窗口统一运行多种编码 Agent**

基于 Electron 的跨平台桌面应用，将已安装的编码 Agent（Claude Code、Codex、Gemini CLI 及任何支持 Agent Client Protocol 的工具）汇集在一个窗口中，支持按任务分配独立 git worktree、并排查看会话、落地前审阅 diff。内置命令防护（安装/部署/外发数据需确认，拒绝读密钥或越界写入）、Canvas 例程、MCP/扩展、成本限额。数据留在本地。macOS 用 Homebrew/DMG，Windows/Linux 有安装包/AppImage，或用 Node 24 从源码运行。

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

- 聚合已装 Agent 与任何 ACP 协议实现，可中途切换模型/Agent
- 一键 worktree：独立分支、自动装依赖、复制选定 env 文件
- 命令防护：危险操作先询问，破坏性操作前自动存版本
- Canvas 例程、项目记忆、MCP 与扩展支持

## 适用场景

- 在一个窗口里并行管理多个编码 Agent 的任务
- 合并前集中审阅各 Agent 产出的改动或 PR
- 需要命令防护与成本限额的编码 Agent 使用环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Every coding agent, one window.**
> L32: **Any agent, any model.** Claude Code, Codex, Gemini CLI, OpenCode, Cursor and GitHub Copilot show up
> L34: Agent Client Protocol. The built-in agent is

## 星数曲线

```mermaid
xychart-beta
    title "AadiXC0DE/graphe 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5d40a8686814` · [字段定义](../../DATASET.md)*
