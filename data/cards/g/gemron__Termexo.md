# gemron/Termexo

⭐ 130 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 组织维护 · 中文 README

**给编码 agent 提供本地终端工作台：多 agent 并行、会话恢复与手机接管**

基于 Tauri 2 + Angular 22 的本地终端工作台，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 八种 agent 各开一个项目终端；核心机制包括本地 MCP 服务器（让一个 AI 操作另一个 agent）、原生会话搜索恢复、跨 agent 会话交接包、浮动 HUD 提示待处理终端、自建 relay/局域网/VPN 的手机远程接管，以及配套的 Fleet 多机任务路由应用。MIT 许可，无需账号，不包含模型订阅；MCP 与远程访问默认关闭。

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

- 本地 MCP 服务器让 AI 用自然语言控制工作台与终端
- 支持八种编码 agent CLI，自动连接免配置
- 原生会话搜索恢复与跨 agent 交接（handoff）
- 自建 relay 或可信 LAN/VPN 从手机重连终端，AES-256-GCM 加密会话

## 适用场景

- 同时给多个 agent 分派实现、测试、代码审查并跟进进度
- 离开工位后用手机查看输出、回应审批和发送指令
- 把一段会话连同上下文交接给另一个 agent 或接手的工程师
- 用 Fleet 在多台机器间按难度路由任务并做限额故障转移

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local terminal workbench for your coding agents.
> L25: Let Claude Code implement a change while Codex reviews the diff beside it. Termexo gives each agent a terminal in y
> L89: 1. Open **Settings → AI control (MCP)**. Enable the local server, keep automatic connection checked, and allow term

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 49 --> 135
    line [56, 58, 59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 128]
```

2026-11-20 56 → 2026-12-19 128（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `326132da18d8` · [字段定义](../../DATASET.md)*
