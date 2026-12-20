# qwwiwi/dashi-plugin-claude-code

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/qwwiwi/dashi-plugin-claude-code) · 个人维护

**把正在运行的 Claude Code 会话接入 Telegram 的通道插件**

一个 Claude Code 通道插件（Bun + TypeScript，grammY 处理 Telegram）：让机器人监听一个或多个聊天，把消息推入同一个常驻 Claude Code 会话并由其回复，用量计入 Max 订阅而非按消息单独 SDK 计费；支持多聊天路由到按聊天划分的 tmux 会话、媒体转发、语音转写、终端面板镜像，回包经密文脱敏、HTML 校验、分段与限速。需先安装 claude CLI、Bun、tmux 与 Git，通过安装脚本部署 systemd/LaunchAgent 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单常驻会话桥接 Telegram，替代逐消息的 claude -p 网关模式
- 多聊天模式下按聊天路由到独立 tmux 会话，persona 覆盖注入
- 三类进度面板：状态气泡、活动滚动消息、任务里程碑镜像
- allowlist 门控、防伪造回复校验、密文脱敏与令牌桶限速

## 适用场景

- 在 Telegram 里远程操作主机上的 Claude Code 会话
- 一个机器人同时服务个人 DM、工作群与沙箱聊天
- 迁移旧的 claude -p 网关部署并做只读诊断

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L67: **A Telegram → Claude Code channel plugin.** It turns an ordinary, live Claude Code session into a Telegram agent: 
> L93: It is a Claude Code **channel plugin** (Bun + TypeScript, grammY for Telegram, Zod for validation). The message flo
> L148: `MultichatRouter` (`src/router/multichat-router.ts`, default **OFF**) routes incoming messages across several **pe

## 星数曲线

```mermaid
xychart-beta
    title "qwwiwi/dashi-plugin-claude-code 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-21 25 → 2026-12-20 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a436b4e5fbea` · [字段定义](../../DATASET.md)*
