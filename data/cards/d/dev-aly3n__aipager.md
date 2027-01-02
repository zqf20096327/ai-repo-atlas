# dev-aly3n/aipager

⭐ 27 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dev-aly3n/aipager) · [官网](https://aipager.run) · 个人维护

**用 Telegram 在手机上远程控制本机 Claude Code 会话**

aipager 是一个运行在用户自己电脑上的守护进程，把 Claude Code 终端会话接入 Telegram：每轮生成一张自我更新的消息卡片，显示工具调用、上下文、成本与改动行；用户可在回合中途插入消息，权限提问以按钮形式回复。支持 Ask/Auto/Full access 三种权限模式、群组多成员角色（owner/admin/user/read_only）、审计日志、Mini App 仪表盘与 15 种界面语言。依赖本机已登录的 Claude Code 与自建 Telegram bot，会话在 dtach 中运行，关闭终端后仍持续。MIT 许可，支持 Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮一张自我编辑的卡片：工具调用、上下文、成本与改动行
- 三种权限模式（Ask/Auto/Full access），/mode 随时切换
- 群组协作：按成员角色执行，限制各自根目录，附审计日志
- 会话运行于 dtach，关闭终端/断开 SSH 后继续运行

## 适用场景

- 离开电脑时用手机跟进并干预 Claude Code 的运行
- 团队共享一个 bot，按角色分配执行权限并留审计记录
- 在 VPS/NAS/树莓派上用 Docker 挂载工作区运行会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L121: Claude Code runs in a real terminal, inside `dtach`, so nobody has to keep a window open. Each step fires a hook t
> L125: Linux or macOS, any architecture. You need Claude Code, logged in on this computer, and a Telegram bot: create one

## 星数曲线

```mermaid
xychart-beta
    title "dev-aly3n/aipager 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-31", "2027-01-02"]
    y-axis "stars" 21 --> 28
    line [22, 25, 27, 27]
```

2026-12-03 22 → 2027-01-02 27（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `844cfd7aeeb1` · [字段定义](../../DATASET.md)*
