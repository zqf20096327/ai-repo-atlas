# boadij/pi-bots

⭐ 6 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/boadij/pi-bots) · [官网](https://pi.dev/packages/pi-bots) · 个人维护

**把 Pi 编码 agent 接入 GitHub/Telegram 的通信扩展**

Pi Bots 是 Pi 编码 agent 的扩展包，将任意 Pi 会话变成可通过 GitHub 评论或 Telegram 消息寻址的 bot：发送请求、接收回复、交换文件、用表情回应表示批准。一个会话可同时挂 GitHub 与 Telegram，共享模型上下文；每个 Pi 会话可配置独立身份、模型与指令形成多个 bot。提供 /bot 系列命令管理监听器、收件箱与暂停通信。README 声明项目处于早期开发，更新前需查看 release notes。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- GitHub 评论 @提及即可向 Pi 会话发请求并收到回复
- Telegram 中可自然聊天、转发消息、交换文件与按钮回应
- 多个 bot 各自独立身份、模型与指令
- 同一会话的多个 provider 共享模型上下文

## 适用场景

- 在 PR 评论里让 agent 审查并回复改动
- 手机 Telegram 上远程指挥本地 Pi 会话
- 同时运行 manager/developer/reviewer 多个 bot 分工协作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Talk to your Pi agents from GitHub or Telegram.
> L6:  Turn any Pi session into an addressable bot. No additional infrastructure required.
> L21: Pi Bots handles communication; your agent decides what to do. 👀 confirms delivery, not task completion.

## 星数曲线

```mermaid
xychart-beta
    title "boadij/pi-bots 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5 --> 8
    line [7, 6, 6]
```

2026-12-14 7 → 2026-12-25 6（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3ed2627253ba` · [字段定义](../../DATASET.md)*
