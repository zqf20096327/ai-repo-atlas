# chuckwu0/larkway

⭐ 18 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/chuckwu0/larkway) · [官网](https://larkway.dev) · 个人维护 · 中文 README

**把本地 Claude Code/Codex 订阅接入飞书，供团队 @ 提问**

Larkway 是连接飞书消息与本地编码 agent 运行时的桥接器：团队成员在飞书线程中 @ 机器人，程序在本机以子进程方式运行 Claude Code、Codex、pi 或 Antigravity CLI，读取真实代码库、执行命令并将流式输出以卡片形式回帖。支持 thread→session 映射续接上下文、空闲会话回收、多机器人共存、Web UI 管理面板，并可通过 launchd/systemd 注册为常驻服务。README 明确其边界：不做 Git API 调用、不创建 worktree、不做编排逻辑，这些由 agent 自行决定。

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

- 将 Claude Code/Codex/pi/Antigravity 四种后端 CLI 以子进程方式桥接到飞书
- thread_id→session_id 映射实现会话连续性，跟进消息恢复上下文
- larkway doctor 环境自检与 --fix 自动安装缺失依赖
- launchd/systemd 服务化守护与本地 Web UI 管理面板

## 适用场景

- 团队成员在飞书群里 @ 机器人询问代码库实现细节
- 数据分析师/PM/QA 自助查询指标口径、API 端点与 bug 复现
- 将飞书话题转为任务，由机器人认领并同步生命周期

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L7: You @ the bot in a Feishu thread. It runs on your machine — reading your real codebase, executing commands, opening 
> L36: - Feishu long-connection subscriber (inbound events)
> L42: **What Larkway does NOT do** — the agent decides everything else:

## 星数曲线

```mermaid
xychart-beta
    title "chuckwu0/larkway 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-12", "2026-12-28"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-29 17 → 2026-12-28 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4a38a3b89dbb` · [字段定义](../../DATASET.md)*
