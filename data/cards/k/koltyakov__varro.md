# koltyakov/varro

⭐ 32 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/koltyakov/varro) · [官网](https://varro.one) · 个人维护

**在 VS Code 中运行 OpenCode 的工作台扩展**

将 OpenCode 嵌入 VS Code 的扩展，提供项目感知聊天、并行会话、计划与变更评审、模型与权限控制、提交信息生成及用量统计。OpenCode 负责代理、提供方、模型、技能与 MCP 配置，Varro 读取该配置并给出 VS Code 界面，支持 OpenCode v2 与 v1 的自动检测。支持 VS Code 与 VSCodium，桌面通知与听写功能要求本地桌面环境，不支持 SSH、WSL 或容器场景。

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

- 并行会话管理：队列任务、中途引导、子会话链接到父会话
- 按会话选择权限模式（Default/Auto/Full access）与计划、diff 评审
- 发送编辑器上下文（选区、诊断、终端输出）而无需复制粘贴
- /stats 跨项目 token、配额与时长用量报告及 CSV 导出

## 适用场景

- 在 VS Code 中管理多个并行的编码代理会话
- 按会话控制代理权限并评审计划与代码变更
- 跟踪多项目的 token 用量与提供方配额

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Varro runs OpenCode inside VS Code. It adds project-aware chat, parallel sessions, plan and change review, model and
> L13: OpenCode remains responsible for agents, providers, models, commands, skills, MCP servers, and their configuration.
> L48: Varro provides UI for sessions, chat, tools, queues, permissions, models, MCP connections, plans, and todos. Agents

## 星数曲线

```mermaid
xychart-beta
    title "koltyakov/varro 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-11-29", "2026-12-19", "2026-12-20"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-11-21 29 → 2026-12-20 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4555474bc94d` · [字段定义](../../DATASET.md)*
