# chuckwu0/larkway

⭐ 18 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/chuckwu0/larkway) · [官网](https://larkway.dev) · 个人维护 · 中文 README

**把本地 Claude Code/Codex 订阅接入飞书的团队 @ 机器人**

在飞书群线程与本机编码 agent 运行时之间架设桥接：用户在飞书 @ 机器人，Larkway 以子进程方式在本机启动已登录的 Claude Code、Codex、pi 或 Antigravity CLI，让其读取真实代码库、执行命令、提交 MR，并以飞书卡片流式回传结果。核心机制包括飞书长连接事件订阅、thread→session 上下文续接、空闲会话回收、launchd/systemd 守护进程，以及 Web UI 管理台。README 用大篇幅声明其安全边界：agent 子进程不被沙箱隔离，默认 bypassPermissions 下以宿主用户权限全权执行，且存在提示注入风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude Code/Codex/pi/Antigravity 四种后端，复用既有订阅登录与凭据
- 飞书线程映射持久 session_id，跟进消息续接上下文
- larkway start 注册为系统服务（launchd/systemd），Web UI 本地管理
- 群 ID 白名单 chats: 控制触发范围，文档声明无沙箱与提示注入风险

## 适用场景

- 团队成员在飞书群里 @ 机器人查询代码库实现细节
- 让 coding agent 读取真实仓库并代为开 MR、复现 bug
- 数据分析师/PM 无需找工程师即可自助提问 API 与指标口径

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L36: - Feishu long-connection subscriber (inbound events)
> L70: |**Claude Code**|`claude`|Local subscription login (`~/.claude/.credentials.json`)|Your existing Claude subscriptio

## 星数曲线

```mermaid
xychart-beta
    title "chuckwu0/larkway 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-12", "2026-12-30"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-01 17 → 2026-12-30 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `91000b2c50f6` · [字段定义](../../DATASET.md)*
