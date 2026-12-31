# micro/mu

⭐ 448 · Go · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/micro/mu) · [官网](https://micro.mu) · 组织维护

**个人 AI agent 工作区：对话式委托任务并管理成果**

Mu 是一个自托管的个人工作区，内置助手 Micro，用户用自然语言描述需求（如晨间简报或生成小应用），agent 在后台执行，结果进入 Inbox 或 Apps，任务进度在 Work 中跟踪。功能覆盖聊天、Feed、邮件消息聚合、Studio 应用生成与工作流调度、MCP 接入外部助手、日历/笔记等工具服务。单一 Go 二进制提供服务器、Web 工作区与 CLI，可选择本地或托管模型；核心服务在不配置模型时也可运行。AGPL v3 开源，另提供商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 @ 唤起内置助手 Micro，自然语言委托任务并后台执行
- Studio 中描述、试用并迭代生成应用，可分享链接
- Inbox 聚合邮件、消息与 agent 结果，Work 跟踪任务运行
- 单一 Go 二进制自托管服务器/Web/CLI，支持 MCP 连接外部助手

## 适用场景

- 用自然语言让 agent 生成并维护个人小应用
- 把日历、笔记、搜索等工具开放给 agent 调用
- 自托管环境里调度周期性任务并查看运行结果
- 在终端通过 CLI 向同一个助手提问

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Mu is a personal workspace where AI agents do work for you. Press **@** to open a conversation with Micro, the built
> L18: - **Self-hosting** — Run the server, web workspace and CLI from one Go binary with a local or hosted model.

## 星数曲线

```mermaid
xychart-beta
    title "micro/mu 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26", "2026-12-31"]
    y-axis "stars" 443 --> 449
    line [444, 445, 446, 447, 448, 448]
```

2026-12-16 444 → 2026-12-31 448（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4aadbddb198b` · [字段定义](../../DATASET.md)*
