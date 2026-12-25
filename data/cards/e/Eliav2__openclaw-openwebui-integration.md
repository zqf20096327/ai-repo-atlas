# Eliav2/openclaw-openwebui-integration

⭐ 21 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Eliav2/openclaw-openwebui-integration) · [官网](https://eliav2.github.io/openclaw-openwebui-integration/) · 个人维护

**在 Open WebUI 中对话并可视化 OpenClaw agent 的集成管道**

将 OpenClaw agent 接入 Open WebUI 的集成组件：通过 WebSocket 连接运行中的 Gateway 原生协议，在 Open WebUI 中以卡片呈现工具调用、以对话框呈现 agent 的提问选择、以独立面板展示子 agent 进度与上下文/限流状态。支持会话中插话不中断运行、页面重载与 Gateway 重启后续传回复、cron 与子 agent 主动回帖、频道中 @ 提及。安装需 uv，安装后需在 Gateway 侧批准设备。README 明确其本身不是 agent，且以完全权限驱动 agent，需阅读 Security 说明。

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

- 工具调用以卡片实时展示命令与输出
- agent 提问以选项卡片呈现，选择后运行继续
- 每个子 agent 独立卡片，结果自动回传聊天
- 重载/重启后续传，一个聊天对应一个 Gateway 会话

## 适用场景

- 在 Open WebUI 界面中操作 OpenClaw agent 并观察执行过程
- 让 agent 在执行中向用户提问并按选择继续任务
- 在频道中 @ agent 使其在会话线程中作答

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2b8eec717983` · [字段定义](../../DATASET.md)*
