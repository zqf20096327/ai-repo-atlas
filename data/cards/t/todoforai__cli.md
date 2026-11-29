# todoforai/cli

⭐ 92 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/todoforai/cli) · 组织维护

**开发者在终端创建并管理 TODOforAI 云端 AI agent 任务**

TODOforAI 服务的命令行客户端：通过 npm 全局安装，可从终端用自然语言提示创建任务，经 WebSocket 与后端通信；本地 bridge 进程负责 shell 执行、文件 I/O 与工具调用，CLI 退出后任务继续运行，可 --resume 重连。支持注册表模板创建、只读检查、收件箱通知、云机器规格调整与计费，并通过 ACP 协议集成 Zed、JetBrains、VS Code 编辑器。需 Node.js 20+，使用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 bridge 执行 shell/文件/工具调用，CLI 退出后任务存活并 --resume 重连
- 通过 ACP 协议接入 Zed、JetBrains、VS Code 等编辑器
- 注册表模板创建任务，交互式补全缺失输入
- 收件箱通知与项目成员定向推送（每日限额）

## 适用场景

- 在终端直接下发并跟踪 AI agent 编程任务
- 在 Zed/JetBrains/VS Code 中通过编辑器驱动 agent
- 团队内通过项目通知机制提醒成员查看任务结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Create and manage TODOforAI tasks from your terminal.
> L11: tfa-cli "Fix the login bug"
> L28: The CLI talks to the backend over WebSocket; **shell execution, file I/O, and tool calls happen in the bridge** run

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/cli 星数(近 24 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 24 --> 98
    line [35, 36, 39, 42, 45, 46, 47, 30, 62, 68, 71, 72, 75, 74, 79, 80, 83, 86, 85, 87, 88, 90, 91, 92]
```

2026-10-27 35 → 2026-11-29 92（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f1dcc6a50114` · [字段定义](../../DATASET.md)*
