# gemron/Termexo

⭐ 132 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 个人维护 · 中文 README

**给开发者集中管理多个编码 agent CLI 的本地工作台**

基于 Tauri 2 + Angular 22 的桌面工作台，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 各分配一个项目终端，并提供全局工作中心（跨项目查看待输入/审批/失败状态）、项目记忆保存与跨 agent 会话交接、本地 MCP 服务器让 agent 相互操作、手机远程回复与任务队列、GitHub Issue 转发布草稿及多机 Fleet 配套应用。不含模型订阅，需自行安装配置所选 agent CLI 与模型访问；Windows/Mac/Linux 提供安装包，也可经 npx 运行 npm 包。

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

- 跨项目全局工作中心（Ctrl+ShiftK）与浮窗状态 HUD
- 项目记忆、本地 transcript 搜索与跨 agent 会话交接
- 内置本地 MCP 服务器，八种 CLI 自动连接无需配置
- 手机经自建 relay/LAN/VPN 远程回复与队列非交互检查

## 适用场景

- 在一台开发机上并行跑多个编码 agent 并切换跟进
- 从手机回复 agent 的审批请求并排队后续检查
- 把一个 agent 的会话上下文交接给另一个 agent
- 将 GitHub Issue 跟踪到本地 release 草稿与验证回执

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: One developer, multiple AI agents, shipping continuously from anywhere. Let Claude Code implement a change while Co
> L102: MCP connects AI to Termexo. **Ask in everyday language; no tool names or code required.** Install and sign in to t
> L104: 1. Open **Settings → AI control (MCP)**. Enable the local server, keep automatic connection checked, and allow ter

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 115 --> 133
    line [116, 123, 124, 125, 127, 128, 127, 128, 130, 131, 130, 131, 132, 132]
```

2026-12-03 116 → 2027-01-02 132（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3d4492f1e7e1` · [字段定义](../../DATASET.md)*
