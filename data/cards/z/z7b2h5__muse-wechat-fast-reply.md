# z7b2h5/muse-wechat-fast-reply

⭐ 22 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/z7b2h5/muse-wechat-fast-reply) · 个人维护 · 中文 README

**给 Muse Agent 接入微信私聊的低延迟桥接层**

将 Muse（或任意 Agent）接入微信私聊的本地桥接项目，基于腾讯官方 iLink 协议与上游 wechat-ilink-bridge。通过 35 秒长轮询、typing 输入状态指示、180 秒温存窗口、连发合并与长任务回执等机制压缩回复延迟；凭据仅存于本地 state/ 目录，不要求第三方模型 API Key，消息由用户自己的 Agent 处理。README 同时说明 iLink 单会话顶号与平台风控等限制。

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

- 35s 真长轮询与 180s 温存窗口，同会话追问免冷启动
- typing 即时反馈与长任务回执（先回「收到，正在办」）
- 基于腾讯官方 iLink 协议，凭据只存本地不进仓库
- 提供 systemd 服务与一句话交给 Agent 的部署流程

## 适用场景

- 在微信里直接与自己的 Muse Agent 私聊对话
- 给没有微信入口的 Agent 加一个移动端聊天通道
- 让 Agent 在连续聊天中保持同会话快速响应

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: 本项目把 Muse 接入微信私聊，并把回复速度压到架构允许的极限：
> L37: 基于上游项目 DONGH4O/wechat-ilink-bridge（MIT，见 LICENSE；上游原 README 附于文末）。本仓库在上游 0.2.0 基础上加了本地适配层与一组速度/可靠性优化。
> L97: WeChat-iLink Bridge（`wxb`）是一个面向 AI Agent 的微信 iLink 本地桥接 CLI。当前源码版本为 `0.2.0`：`wxb send` 支持文本、文件、图片和可选 typing 状态，`wxb

## 星数曲线

```mermaid
xychart-beta
    title "z7b2h5/muse-wechat-fast-reply 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 23
    line [12, 15, 16, 19, 21, 22, 22]
```

2026-12-25 12 → 2027-01-02 22（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `58857e5ea343` · [字段定义](../../DATASET.md)*
