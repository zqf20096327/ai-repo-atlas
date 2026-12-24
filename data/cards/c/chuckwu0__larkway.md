# chuckwu0/larkway

⭐ 18 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/chuckwu0/larkway) · [官网](https://larkway.dev) · 个人维护 · 中文 README

**把本地 Claude Code/Codex 订阅接入飞书，团队 @ 即可用的代理桥**

Larkway 是一个桥接程序：把飞书群里的 @-mention 事件转发给本机运行的 coding agent（Claude Code、Codex、Antigravity/Gemini 或通过 pi 的自定义模型），agent 在用户机器上以用户权限读写代码库、执行命令、开 MR，结果以飞书卡片流式回帖。本体只做事件订阅、子进程生命周期、会话持久化与卡片更新，不做编排与沙箱；通过 chats 白名单与权限模式控制触发范围。npm 全局安装，支持 launchd/systemd 常驻与本地 Web UI 管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Claude Code、Codex、pi、Antigravity 四种后端，复用已有订阅登录
- 飞书线程 ↔ 持久 session_id，跟进消息恢复上下文
- larkway start 注册 launchd/systemd 服务，崩溃自动重启
- 主题与飞书任务双向同步生命周期（完成/失败/移交/逾期）

## 适用场景

- 团队成员在飞书群里 @机器人询问代码实现细节
- 让 agent 在本机真实仓库上执行命令并回帖结果
- 将飞书话题转成任务并由 agent 跟踪生命周期

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L7: You @ the bot in a Feishu thread. It runs on your machine — reading your real codebase, executing commands, opening 
> L36: - Feishu long-connection subscriber (inbound events)
> L49: This boundary is intentional. Workflow changes go into your repository's agent guides, not into Larkway.

## 星数曲线

```mermaid
xychart-beta
    title "chuckwu0/larkway 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-12", "2026-12-24"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-25 15 → 2026-12-24 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5a1f2c3d308d` · [字段定义](../../DATASET.md)*
