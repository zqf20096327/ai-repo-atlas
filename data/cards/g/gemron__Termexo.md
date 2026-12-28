# gemron/Termexo

⭐ 131 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 个人维护 · 中文 README

**本地优先的多 AI 编码代理工作台：统一终端、记忆与任务分发**

基于 Tauri 2 + Angular 的桌面工作台，为 8 种编码代理 CLI（Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI）各提供项目内终端，并通过 Global Work Center（Ctrl+Shift+K）跨工作区聚合等待输入/审批/失败状态。支持跨代理会话交接、本地项目记忆、本地 MCP 让一个代理操作另一个代理、GitHub Issue 到发布草稿的流转、手机经自建 relay/LAN/VPN 回连，以及配套的 Fleet 多机任务路由。不含模型订阅，需自行安装代理 CLI 与模型访问。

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

- 支持 8 种编码代理 CLI，各占一个工作区终端
- 本地 MCP 服务器让代理以自然语言互相下达任务
- Global Work Center 跨项目聚合待办、审批与失败状态
- 手机回连与 Fleet 多机任务路由、难度配额与成本台账

## 适用场景

- 同时用多个代理分工实现、测试与代码审查
- 从手机查看进度、回复审批并下发检查任务
- 把一个代理的对话连同上下文交接给另一个代理
- 在多台机器间按模型/账户路由任务并核验提交

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L25: One developer, multiple AI agents, shipping continuously from anywhere. Let Claude Code implement a change while Co
> L97: 2. Start a new agent terminal in Termexo, or restart an existing one. Claude Code, Codex, OpenCode, Pi Agent, Grok 

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 51 --> 138
    line [58, 59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 130, 131, 130, 131, 131]
```

2026-11-29 58 → 2026-12-28 131（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `523d4c4952c5` · [字段定义](../../DATASET.md)*
