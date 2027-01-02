# dalroot/gramagent

⭐ 4 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/dalroot/gramagent) · [官网](https://dalroot.github.io/gramagent/) · 个人维护

**让 AI agent 以真实用户账号控制 Telegram 的本地守护进程**

以 Go 编写的非官方 Telegram 客户端，以无界面守护进程形式以真实用户账号登录 MTProto，为 agent 提供本地 HTTP API（仅监听 127.0.0.1，Bearer 认证）与 CLI。功能覆盖收发消息、历史分页、聊天导出、账号设置、Telegram Business 全量接口、代理、多账号，以及通过 bot 连接器实现的 owner 审批卡与双向通信。需 Go 1.27+ 源码编译；README 建议使用专用手机号，勿在主账号测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久 MTProto 连接 + 实时新消息推送（非轮询）
- 本地 HTTP API（127.0.0.1，Bearer token）与一键式 CLI 命令
- bot 连接器：审批卡门控设置步骤，owner 专属双向聊天/媒体/任务面板
- Telegram Business 36 项账号主能力与多账号支持

## 适用场景

- 让 AI agent 读写我的 Telegram 消息并自动处理新消息
- 通过 Telegram bot 面板审批 agent 的操作并接收通知
- 批量管理频道/群组、清理账号、导出聊天记录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: **AgentGram** is an independent, unofficial Telegram client built for AI
> L54: - Local HTTP API on `127.0.0.1` only, Bearer-token authenticated
> L55: - CLI for one-shot commands (`whoami`, `chats`, `read`, `send`, `settings`, `proxy`, …)

## 星数曲线

```mermaid
xychart-beta
    title "dalroot/gramagent 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1c23cc89a27c` · [字段定义](../../DATASET.md)*
