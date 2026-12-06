# todoforai/cli

⭐ 104 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/todoforai/cli) · 组织维护

**终端里创建并管理 TODOforAI AI 任务、本地执行工具调用的 CLI**

tfa-cli 是 TODOforAI 平台的命令行客户端：从终端以 prompt、stdin 管道或模板创建 todo，由本地 bridge 进程通过 WebSocket 与后端通信，shell 执行、文件 I/O 与工具调用都在本机完成；CLI 退出后 bridge 保持运行，任务可 --resume 重连。提供只读检查、JSONL 审计日志导出、站内通知与团队聊天命令、云机器规格调整，并经 ACP 协议接入 Zed、JetBrains、VS Code 等编辑器。需 Node.js 20+，MIT 许可。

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

- 本地 bridge 执行 shell、文件 I/O 与工具调用，任务脱离 CLI 存活并可 resume
- 审计日志导出：每个工具调用/审批/权限变更一行 JSON 事件
- ACP 协议接入 Zed、JetBrains、VS Code 等编辑器驱动 agent
- 站内通知、团队聊天与云机器规格/计费管理命令

## 适用场景

- 在终端把自己的任务交给 AI agent 在本机执行
- 导出 JSONL 审计日志核查 agent 的每次工具调用
- 在 Zed/JetBrains/VS Code 中把本地 agent 作为自定义 agent 接入
- 团队协作中给成员发通知或以 agent 身份发消息

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Create and manage TODOforAI tasks from your terminal.
> L28: The CLI talks to the backend over WebSocket; **shell execution, file I/O, and tool calls happen in the bridge** run

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/cli 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 23 --> 111
    line [30, 62, 68, 71, 72, 75, 74, 79, 80, 83, 86, 85, 87, 88, 90, 91, 92, 94, 97, 99, 101, 104, 104]
```

2026-11-06 30 → 2026-12-06 104（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0f748f12aef4` · [字段定义](../../DATASET.md)*
