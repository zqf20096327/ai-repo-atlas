# gemron/Termexo

⭐ 131 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 组织维护 · 中文 README

**本地编码 agent 终端工作台：多 agent 终端管理、MCP 控制与手机远程续接**

基于 Tauri 2 与 Angular 的桌面应用，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 等编码 agent 提供工作台：每个 agent 一个项目终端，支持会话搜索与恢复、跨 agent 会话交接、浮动 HUD 提示待处理的输入/审批、任务板。通过本地 MCP 服务器让 AI 读写工作区与终端；可通过自建 relay、可信 LAN 或 VPN 从手机重连终端，另有 Fleet 伴侣应用做多机任务路由。MIT 许可，无账户要求，不含模型订阅。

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

- 支持 8 种编码 agent CLI 的多终端工作台与会话恢复
- 本地 MCP 服务器支持自然语言让一个 AI 操作另一个 agent
- 自建 HTTPS relay 或 LAN/VPN 实现手机远程重连，会话帧 AES-256-GCM 加密
- Fleet 伴侣应用按任务难度匹配节点、账户与模型

## 适用场景

- 同时运行多个编码 agent 分别做实现、测试与代码审查
- 离开电脑后从手机查看 agent 进度并回复审批
- 把一个 agent 的会话带上下文交接给另一个 agent
- 在多台机器间按难度路由编码任务并跟踪成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A local terminal workbench for your coding agents.
> L25: Let Claude Code implement a change while Codex reviews the diff beside it. Termexo gives each agent a terminal in y
> L91: 1. Open **Settings → AI control (MCP)**. Enable the local server, keep automatic connection checked, and allow term

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 51 --> 138
    line [58, 59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 130, 131, 130, 131, 131]
```

2026-11-28 58 → 2026-12-27 131（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `567f1d56102c` · [字段定义](../../DATASET.md)*
