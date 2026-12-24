# wxkingstar/CoreMan

⭐ 19 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/wxkingstar/CoreMan) · 个人维护 · 中文 README

**自托管 AI 员工平台：让团队在飞书/企微里指挥 AI 编程助手干活**

以 Docker Compose 部署的管理端，配合装在 Linux/macOS 用户环境里的 Runtime 守护进程，把 Claude Code、Codex、OpenCode、Antigravity 四种 CLI 接入飞书与企业微信聊天：群里 @ 或私聊即可派活，结果以富卡片流式发回。平台负责机器人扫码创建、排队调度、团队权限、多席位与额度切换、技能审批、定时任务和审计日志。模型额度由用户自备，运行时不支持 Windows。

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

- 扫码即建飞书/企业微信机器人，长连接无需公网 IP
- 接入 Claude Code、Codex、OpenCode、Antigravity 四种 CLI 底座
- 多席位管理，额度用完自动换席位/换机器/换底座
- 以提问人身份读写飞书与业务系统，写操作先确认

## 适用场景

- 在飞书群里让 AI 员工汇总讨论、整理周报
- 让 AI 员工在 Git 仓库里改代码、开 PR
- 给团队成员分配个人 AI 助理盯消息、管待办
- 管理员集中管控多台机器上的 AI 运行时与额度

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L11: **把 Claude Code、Codex 等 AI 编程助手变成团队在飞书、企业微信里随时能找的 AI 员工。**
> L50: - **CoreMan** 是用 Docker Compose 部署的管理端，负责收发聊天消息、排队调度、权限和数据存储。
> L151: - **运行时**：Claude Code、Codex、OpenCode、Antigravity 四种底座；人人可注册私有或公开的运行时；多席位管理台登录与整机切换；额度按账号采集展示；额度用完时自动换席位、换机器、再换底座，工

## 星数曲线

```mermaid
xychart-beta
    title "wxkingstar/CoreMan 星数(近 8 点)"
    x-axis ["2026-10-18", "2026-10-24", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 20
    line [3, 4, 13, 15, 16, 17, 19, 19]
```

2026-10-18 3 → 2026-12-24 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `721cd385575a` · [字段定义](../../DATASET.md)*
