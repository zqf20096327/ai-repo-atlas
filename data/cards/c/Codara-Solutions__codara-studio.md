# Codara-Solutions/codara-studio

⭐ 98 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Codara-Solutions/codara-studio) · [官网](https://studio.codarasolutions.com) · 组织维护

**统一管理多个 AI 编码 agent 的桌面控制台**

开源 Electron 桌面应用，将本机已有的 Claude Code、Codex、Grok、Pi 等 agent 工具集中到一个窗口运行：同一会话可在聊天与终端间切换，支持 agent 互相调用（子 agent）、共享任务清单与校验文件，提供 diff 审查、worktree 并行、GitHub PR 流程、内置浏览器与 MCP 服务器（agent 可操作页面）、SSH 工作区与手机访问。自身不提供模型，使用用户已有的账号与订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一会话在 Chat 与 Terminal 间切换且进度保留
- 多 agent 协作：互相调用、共享 TASKS.md 任务清单与 verify.json 校验
- 内置 MCP 服务器使 agent 可控制浏览器页面
- SSH 工作区配合 tmux 可在断开后继续运行

## 适用场景

- 在多个项目中同时管理多个编码 agent 并追踪谁需要人工介入
- 让一个 agent 起草、另一个 agent 审查代码改动
- 通过手机远程处理终端、文件和 PR

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: Codara Studio puts them on one desk. It runs the agent tools already on your
> L27: work before you commit it. Studio has no model of its own to sell you.
> L113: Agents connected to Studio's MCP server can open pages,

## 星数曲线

```mermaid
xychart-beta
    title "Codara-Solutions/codara-studio 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 69 --> 100
    line [71, 84, 97, 96, 97, 98, 98]
```

2026-12-16 71 → 2026-12-31 98（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9aafe2137517` · [字段定义](../../DATASET.md)*
