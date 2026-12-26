# gemron/Termexo

⭐ 131 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 组织维护 · 中文 README

**为编码 Agent 提供本地终端工作台，支持多 Agent 并行与手机续接**

基于 Tauri 2 与 Angular 22 构建的桌面终端工作台，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 八种编码 Agent 各分配终端，支持会话恢复、Agent 间任务交接、浮动状态 HUD、本地 MCP 服务器让 AI 操控终端，以及通过自建 relay 或局域网/VPN 从手机重连续接终端。配套 Fleet 应用做多机任务路由。MIT 许可，无需账号；Agent CLI 与模型订阅需用户自行安装配置。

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

- 八种编码 Agent 的终端管理与原生会话恢复
- 本地 MCP 服务器支持用自然语言让 AI 操控工作台终端与任务
- 自建 HTTPS relay/局域网/VPN 从手机重连终端，会话帧 AES-256-GCM 加密
- Termexo Fleet 配套应用按难度将任务路由到不同机器、账号与模型

## 适用场景

- 让 Claude Code 实现改动同时用 Codex 审查 diff
- 编辑代码时通过浮动 HUD 查看哪个 Agent 需要确认或输入
- 离开工位后用手机回复 Agent 的审批请求
- 把任务按难度路由到多台机器的账号与模型上执行

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local terminal workbench for your coding agents.
> L25: Let Claude Code implement a change while Codex reviews the diff beside it. Termexo gives each agent a terminal in y
> L91: 1. Open **Settings → AI control (MCP)**. Enable the local server, keep automatic connection checked, and allow term

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 49 --> 138
    line [56, 58, 59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 130, 131, 130, 131, 131]
```

2026-11-27 56 → 2026-12-26 131（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `092e7161670e` · [字段定义](../../DATASET.md)*
