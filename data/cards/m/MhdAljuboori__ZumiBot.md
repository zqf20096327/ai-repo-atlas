# MhdAljuboori/ZumiBot

⭐ 13 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/MhdAljuboori/ZumiBot) · [官网](https://zumibot.run) · 个人维护

**自托管聊天应用：与 Claude Code agent 单聊或群聊**

自托管聊天应用，用于管理和对话 Claude Code agent，支持一对一私聊与多 agent 群聊房间。同一 UI 可在两种环境运行：VPS 上通过 Docker 或 install.sh 部署，浏览器访问，agent 在 PC 关机时继续运行；Linux 桌面以 .deb 安装，可启动本地服务器或连接 VPS。本地与 VPS 服务器相互独立，可选数据同步不迁移 agent 浏览器配置。服务器为每个回复运行 claude CLI，需在容器内完成登录；Computer use 与 agent 浏览器功能仅限 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单聊与多 agent 群聊房间，同一 UI 覆盖 VPS 与桌面
- Docker 一行脚本部署，签名校验、无需 sudo；或 Node.js 22+ systemd 用户服务安装
- 服务器、agent、技能、记忆与插件与 VPS 同步并备份
- 内置 Caddy/nginx 反代配置生成、2FA 设置向导与恢复码

## 适用场景

- 在浏览器或手机上远程与自己的 Claude Code agent 对话
- 多个 agent 放进群聊房间协作
- PC 关机后 agent 在 VPS 上继续运行
- 桌面本地模式与 VPS 之间同步 agent 数据

## 场景标签

`聊天机器人` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Manage your Claude Code agents and chat with them, alone or in group chats. ZumiBot runs in two places with the same
> L39: One thing is left to do by hand, because the server runs the `claude` CLI for every reply and the login has to be

## 星数曲线

```mermaid
xychart-beta
    title "MhdAljuboori/ZumiBot 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-13", "2026-12-20"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-29 12 → 2026-12-20 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `866492d49af9` · [字段定义](../../DATASET.md)*
