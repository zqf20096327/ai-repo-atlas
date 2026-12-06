# gemron/Termexo

⭐ 124 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 个人维护 · 中文 README

**让一个 AI 通过 MCP 操作其他编码 agent 的本地工作台**

基于 Tauri 2 与 Angular 的本地优先桌面工作台，运行于 Windows、macOS 与 Linux。它将 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity 六种 agent 的真实终端集中到一个界面，提供本地 MCP 服务器使接入的 AI 可查找终端、发送提示、提交并读取回复；同时提供工作区组织、原生会话恢复、任务看板、浮动 HUD 状态显示、模型/账户配置管理，以及通过自托管 relay、LAN 或 VPN 从手机重连的远程访问。MIT 许可，无需账号；不包含模型订阅。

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

- 本地 MCP 服务器让 AI 查找终端、发送提示并读取 agent 实际回复
- 六种 agent 的真实终端并列展示，按项目分组为工作区
- 浮动 HUD 显示运行中的 agent、token 用量与等待批准提醒
- 自托管 relay 加 AES-256-GCM 加密帧，支持从手机重连

## 适用场景

- 同时运行多个编码 agent，用 AI 代为发送请求和读取回复
- 通过任务看板和状态提醒跟进 agent 的执行与审批
- 外出时用手机查看进度、处理批准并发送指令

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L34: **Use MCP to let AI operate Claude Code, Codex, OpenCode, Pi Agent, Grok Build, and Antigravity terminals.**
> L60: With several AI coding tools running, you spend time sending requests, checking progress, and copying replies betwe

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 43 --> 131
    line [50, 55, 56, 58, 59, 61, 116, 123, 124]
```

2026-11-06 50 → 2026-12-06 124（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b764dcb545df` · [字段定义](../../DATASET.md)*
