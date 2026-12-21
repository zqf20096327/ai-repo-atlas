# Codara-Solutions/codara-studio

⭐ 96 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Codara-Solutions/codara-studio) · [官网](https://studio.codarasolutions.com) · 组织维护

**为开发者统一管理多个 AI 编码 agent 的桌面控制台**

面向已在终端使用编码 agent 的开发者，将其纳入统一桌面界面：同一会话内切换聊天与实时终端视图，按项目文件夹分组工作区，支持本地与 SSH。内置 shell 集成识别命令/agent 回合边界，每个 CLI 可保存多个账号并切换；agent 可接入内置 MCP 服务器操作浏览器；支持以 CLI+模型+effort 组合编排 worker 的自动化流水线，按计划或 Git/文件夹事件触发。macOS/Windows 提供安装包，Linux 需自行源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一会话内聊天与终端双视图共享进程与账号
- 每个 CLI 管理多账号，切换等效 /login 且保留 MCP 登录与历史
- 内置 MCP 浏览器：agent 可导航、截图、读取 console 与 network
- 自动化编排：CLI worker 与 shell/HTTP/文件/通知步骤按事件或计划运行

## 适用场景

- 在同一界面并排运行多个终端编码 agent 与多个项目
- 为一台机器上的多个 Claude/ChatGPT/Grok 账号做切换管理
- 把编码任务编排成定时或 Git 事件触发的自动化流水线

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Codara Studio is a desktop app for working with Claude Code, Codex, Grok,
> L7: It is for developers who already use terminal coding agents and want one
> L33: - **A browser agents can use.** Agents connected to Studio's MCP server

## 星数曲线

```mermaid
xychart-beta
    title "Codara-Solutions/codara-studio 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 69 --> 99
    line [71, 84, 97, 96, 96]
```

2026-12-16 71 → 2026-12-21 96（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3ff92ec3b47d` · [字段定义](../../DATASET.md)*
