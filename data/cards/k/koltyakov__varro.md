# koltyakov/varro

⭐ 33 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/koltyakov/varro) · [官网](https://varro.one) · 个人维护

**在 VS Code 中运行 OpenCode 的工作台：AI 聊天、并行会话与变更审查**

一个把 OpenCode 嵌入 VS Code 的扩展：提供项目感知聊天、并行会话、计划与 diff 审查、按会话的权限模式、commit message 生成和用量报告。OpenCode 本身负责 agents、providers、模型、MCP 等配置，Varro 读取配置并提供图形界面，支持 OpenCode v1 与 v2 自动检测，兼容 VS Code 与 VSCodium。会话可继续在 OpenCode TUI 中使用；桌面通知、听写、macOS 菜单栏应用等部分功能要求本地桌面环境，不支持 SSH/WSL/容器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行 agent 会话管理与队列控制（暂停、重排、编辑、重试）
- 编辑器上下文直接发送：选区、诊断、终端输出、跨会话引用
- 按会话三种权限模式（Default/Auto/Full access）与计划/diff 审查
- 跨项目 token、配额与用量统计，CSV 导出

## 适用场景

- 在 VS Code 中同时运行多个 AI 编码会话并行处理任务
- 对 AI 生成的计划与代码变更逐一审查后再接受
- 跟踪团队/个人跨项目的模型 token 与配额消耗

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: Varro runs OpenCode inside VS Code. It adds project-aware chat, parallel sessions, plan and change review, model and
> L13: OpenCode remains responsible for agents, providers, models, commands, skills, MCP servers, and their configuration.

## 星数曲线

```mermaid
xychart-beta
    title "koltyakov/varro 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-19", "2026-12-23"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33]
```

2026-11-24 29 → 2026-12-23 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b7142466580f` · [字段定义](../../DATASET.md)*
