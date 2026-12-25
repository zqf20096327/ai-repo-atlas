# todoforai/cli

⭐ 134 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/todoforai/cli) · [官网](https://todofor.ai) · 组织维护

**终端内创建并管理 TODOforAI AI 任务的 CLI 工具**

TODOforAI 平台的命令行客户端，可在终端创建、续跑、检查云端 AI agent 任务；本地通过 bridge 进程执行 shell、文件 I/O 与工具调用（Linux/macOS 自动安装，可自管如 systemd）。支持从模板创建任务、导出 JSONL 审计日志、团队通知与聊天、云机器扩容，并通过 ACP 协议接入 Zed、JetBrains、VS Code 等编辑器。需 Node.js 20+，MIT 许可。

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

- 本地 bridge 进程执行 shell/文件/工具调用，CLI 退出后任务继续运行
- 审计日志导出：每次工具调用、审批、权限变更一行 JSON 事件
- ACP 协议接入 Zed/JetBrains/VS Code，编辑器内驱动 agent
- 团队通知与聊天命令，含每日条数上限

## 适用场景

- 在终端创建并管理运行在云端的 AI agent 任务
- 让编辑器（Zed/JetBrains/VS Code）通过 ACP 驱动本地 agent
- 导出任务审计日志用于合规或排查
- 团队协作场景下由 agent 发送通知与聊天消息

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Create and manage TODOforAI tasks from your terminal.
> L32: The CLI talks to the backend over WebSocket; **shell execution, file I/O, and tool calls happen in the bridge** run
> L129: `tfa-cli acp` speaks the Agent Client Protocol over stdio, so any ACP-capable editor can drive your agent: prompts

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/cli 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 84 --> 138
    line [88, 90, 91, 92, 94, 97, 99, 101, 104, 110, 111, 112, 113, 118, 121, 125, 129, 131, 132, 134, 134]
```

2026-11-26 88 → 2026-12-25 134（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `294e64b8ddd2` · [字段定义](../../DATASET.md)*
