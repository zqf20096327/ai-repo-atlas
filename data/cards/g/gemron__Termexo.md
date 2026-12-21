# gemron/Termexo

⭐ 130 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 个人维护 · 中文 README

**给 coding agent 用户的本地终端工作台：统一管理与操控多个 CLI 代理**

基于 Tauri 2 与 Angular 的本地优先桌面工作台，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 等八个 agent CLI 各提供终端：支持会话恢复、handoff 交接、浮动 HUD 提醒、任务板与审批；通过内置本地 MCP 服务器让一个 AI 操控另一 agent 的终端；可经自建 relay/受信 LAN/VPN 从手机重连终端，并提供 Fleet 伴生应用做多机任务路由。MIT 协议，不强制账号，不含模型订阅。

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

- 支持 8 种 coding agent CLI 的终端管理与原生会话恢复
- 内置本地 MCP 服务器，可用自然语言让 AI 操控其他 agent 终端
- 通过自托管 relay（AES-256-GCM）从手机重连运行中的终端
- Fleet 伴生应用支持多机任务路由、限流切换与本地成本台账

## 适用场景

- 同时运行多个 agent 分别做实现、测试与代码审查
- 离开电脑后用手机查看 agent 进度并回复审批
- 把任务按难度路由到不同机器上的账号与模型
- 将一个 agent 的会话上下文交接给另一个 agent 继续

## 场景标签

 · 领域:开发工具/agent 基础设施

## 证据(README 行号)

> L25: Let Claude Code implement a change while Codex reviews the diff beside it. Termexo gives each agent a terminal in y
> L87: MCP connects AI to Termexo. **Ask in everyday language; no tool names or code required.** Install and sign in to th
> L74: Install and configure your chosen agent CLI and model access; Termexo does not include a model subscription.

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 49 --> 137
    line [56, 58, 59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 130, 130]
```

2026-11-22 56 → 2026-12-21 130（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e1165fc562c4` · [字段定义](../../DATASET.md)*
