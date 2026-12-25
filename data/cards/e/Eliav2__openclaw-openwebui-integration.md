# Eliav2/openclaw-openwebui-integration

⭐ 21 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Eliav2/openclaw-openwebui-integration) · [官网](https://eliav2.github.io/openclaw-openwebui-integration/) · 个人维护

**在 Open WebUI 中与 OpenClaw agent 对话的可视化集成**

连接 Open WebUI 与运行中的 OpenClaw Gateway 的集成层：通过 Gateway 原生协议通信，将 agent 的工具调用渲染为实时卡片、决策提问渲染为选项对话、子 agent 显示在独立面板，支持运行中追加消息、页面重载/重启后恢复回复、Gateway 全部模型选择与频道中被提及应答。通过安装脚本（uv 运行）部署，需在 Gateway 侧批准设备。本身不是 agent，且集成以 agent 全权限运行，暴露给他人聊天前需阅读安全文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具调用实时卡片：可展开查看具体命令与输出
- 决策提问以选项卡片呈现，选择后运行继续
- 子 agent 独立卡片与 Status 对话框（上下文、限流、进度）
- 重载/重启后回复在同一消息中继续

## 适用场景

- 在 Open WebUI 界面中观察 OpenClaw agent 的执行过程
- agent 需要决策时在聊天中直接点选答案
- 在频道中提及 agent 并以线程方式跟进对话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: Chat with your OpenClaw agents from Open WebUI and watch them work: tool calls as cards, questions as dialogs, sub-a
> L10: It connects to your running Gateway over its native protocol; it is not an agent itself.

## 星数曲线

```mermaid
xychart-beta
    title "Eliav2/openclaw-openwebui-integration 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 22
    line [16, 17, 18, 19, 20, 21, 21]
```

2026-11-26 16 → 2026-12-25 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `971c03810d0b` · [字段定义](../../DATASET.md)*
