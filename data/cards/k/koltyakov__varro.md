# koltyakov/varro

⭐ 33 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/koltyakov/varro) · [官网](https://varro.one) · 个人维护

**在 VS Code 中运行 OpenCode 的工作台扩展**

Varro 是一个 VS Code/VSCodium 扩展，在编辑器内运行 OpenCode 并提供图形界面：项目感知聊天、并行 agent 会话、计划与变更审查、按会话的权限模式、commit 信息生成、跨项目用量统计与配额提示。OpenCode 本身负责 agent、provider、模型、MCP 等配置，Varro 读取该配置并对接编辑器上下文与 Source Control。运行前提是本机安装 OpenCode CLI 并加入 PATH；桌面通知与听写功能要求本地桌面环境，不支持 SSH/WSL/容器场景。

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

- 在 VS Code 侧边栏运行 OpenCode 会话，支持并行会话与排队/中途转向
- 发送选区、诊断、终端输出等编辑器上下文，无需复制粘贴
- 按会话选择 Default/Auto/Full access 权限模式，计划与 diff 审查
- /stats 跨项目 token 与成本报告，支持导出 CSV 与会话清理

## 适用场景

- 在 VS Code 里同时开多个编码 agent 会话并行处理任务
- 用图形界面管理 OpenCode 的模型、权限与 MCP 服务器开关
- 根据暂存变更生成 commit 信息并做 AI 引导的变更走读

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Varro runs OpenCode inside VS Code. It adds project-aware chat, parallel sessions, plan and change review, model and
> L13: OpenCode remains responsible for agents, providers, models, commands, skills, MCP servers, and their configuration.
> L24: Install OpenCode where Varro runs: the Windows CLI for native Windows, or inside WSL for a WSL window. Add it to `P

## 星数曲线

```mermaid
xychart-beta
    title "koltyakov/varro 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-11-25 29 → 2026-12-24 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `00f6aceb4411` · [字段定义](../../DATASET.md)*
