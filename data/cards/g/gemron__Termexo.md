# gemron/Termexo

⭐ 131 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 组织维护 · 中文 README

**给开发者本地管理多个编码 Agent 终端的工作台**

基于 Tauri 2 与 Angular 22 的本地优先终端工作台，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 八种编码 Agent 各提供终端面板，支持会话恢复、终端间任务交接、浮窗状态提示、手机经自建 relay/LAN/VPN 远程接入，并通过本地 MCP 服务器让一个 Agent 操作另一个 Agent 的终端与任务。Termexo 本身不含模型订阅，需另行安装配置 Agent CLI。MIT 许可，无需账号。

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

- 支持 8 种编码 Agent CLI 的自动连接与多终端并排工作
- 本地 MCP 服务器支持用自然语言让 AI 操作工作台终端与任务
- 自建 HTTPS relay 或 LAN/VPN 实现手机远程接入，AES-256-GCM 加密会话
- Termexo Fleet 伴侣应用跨机器按难度路由任务并记录本地成本

## 适用场景

- 同时运行多个编码 Agent 分别做实现、测试与代码评审
- 在手机上回复 Agent 的审批请求或查看长任务进度
- 把当前会话连同上下文交接给另一个 Agent 继续

## 场景标签

`编码 Agent` · 领域:编码与开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `722ed16a9d7d` · [字段定义](../../DATASET.md)*
