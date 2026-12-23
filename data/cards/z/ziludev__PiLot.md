# ziludev/PiLot

⭐ 4 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ziludev/PiLot) · [官网](https://earendil.com/posts/pi-durable/) · 个人维护 · 中文 README

**macOS + 飞书上的个人自托管编码助手，任务轮次持久化**

基于 Pi Durable 构建的自托管个人编码助手，面向单用户运行于 macOS，通过飞书自定义 App 对话、原生 Go 桌面客户端查看与操控、或终端 REPL 驱动。每个模型请求、工具调用与压缩在执行前先写入 SQLite 检查点，进程被 kill -9 后重启可恢复中断轮次并避免重复回复。含 fail-closed DM 审批（危险调用默认拒绝）、三层记忆、子代理、 durable 提醒/例行任务与 webhook 触发。需 macOS、Node ≥22.6、Go 工具链与 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个轮次先写 SQLite 检查点，kill -9 中断后可恢复续跑
- 飞书 Card 2.0 流式输出、ask_clarify 交互卡与 DM 审批
- 原生 macOS 桌面客户端（Go + mygo/ui over Metal，无 WebView）
- 三层记忆（global/chat/work）与子代理、MCP 服务器支持

## 适用场景

- 在飞书里与个人编码助手对话并下放任务审批
- 在原生桌面客户端查看任务时间线、git diff 与记忆
- 长任务执行中崩溃或重启后不丢失进行中的对话

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: A self-hosted personal coding assistant built on Pi Durable for **macOS + Feishu**. Talk to it in Feishu, inspect a
> L14: > **Personal-first scope:** PiLot is built for a single owner running on macOS with a Feishu custom app (most promp

## 星数曲线

```mermaid
xychart-beta
    title "ziludev/PiLot 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c3472d20979f` · [字段定义](../../DATASET.md)*
