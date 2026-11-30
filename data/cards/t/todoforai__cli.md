# todoforai/cli

⭐ 94 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/todoforai/cli) · 组织维护

**终端里创建和管理 TODOforAI AI 任务队列的 CLI 客户端**

tfa-cli 是 TODOforAI 平台的命令行客户端：从终端创建、恢复、查看 AI agent 任务，通过 WebSocket 与后端通信，shell 执行、文件读写和工具调用由本地运行的 bridge 进程完成，任务在 CLI 退出后继续运行并可 --resume 重新接入。提供审计日志导出（JSONL）、站内通知推送、云端机器规格调整、聊天中展示文件/HTML，并支持 ACP 协议接入 Zed、JetBrains、VS Code 等编辑器。需 Node.js 20+，MIT 许可。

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
- 审计日志导出 JSONL，可按时间/任务/类型过滤
- ACP 协议接入 Zed/JetBrains/VS Code，编辑器内驱动 agent
- 聊天内渲染 HTML/图片/PDF，支持沙箱 iframe 与 bridge 桥接

## 适用场景

- 从终端下发任务给自己的 AI agent 并随时恢复查看进度
- 导出工具调用审计日志做合规检查
- 在 Zed/JetBrains 编辑器中以内联权限提示方式驱动 agent

## 场景标签

 · 领域:开发者工具/AI agent 客户端

## 证据(README 行号)

> L3: Create and manage TODOforAI tasks from your terminal.
> L28: The CLI talks to the backend over WebSocket; **shell execution, file I/O, and tool calls happen in the bridge** run

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/cli 星数(近 24 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 24 --> 100
    line [36, 39, 42, 45, 46, 47, 30, 62, 68, 71, 72, 75, 74, 79, 80, 83, 86, 85, 87, 88, 90, 91, 92, 94]
```

2026-10-28 36 → 2026-11-30 94（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `31b67b8c3a09` · [字段定义](../../DATASET.md)*
