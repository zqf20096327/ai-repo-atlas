# Open-Habitat/open-habitat

⭐ 16 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Open-Habitat/open-habitat) · [官网](https://open-habitat.ai) · 个人维护

**团队自托管的浏览器端 coding agent 多用户托管平台**

自托管的多用户 Web 服务，在一台 Linux 服务器上为团队每人提供一个独立 Linux 账户下的 coding agent，成员通过浏览器使用，无需安装终端或 SSH。内置 worker 并行任务（各自 Git worktree）、中途转向与消息队列、Google/Microsoft 365/Dropbox 数据连接、GitHub/Gitea/GitLab 仓库接入、浏览器终端与 VS Code、语音输入、英文与芬兰文界面。仅支持 Ubuntu 24.04，浏览器会话驱动 Pi agent，处于 0.1.x 预发布阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每人独立 Linux 账户，浏览器内使用 coding agent，无需终端
- 内置 worker 并行：大任务拆分到各自 Git worktree 并汇总结果
- 关闭标签页后任务继续，支持中途转向、排队与答复提问
- 可连个人 ChatGPT/Claude 订阅或 API key，也可由管理员统一提供站点 key

## 适用场景

- 让非工程团队成员在浏览器里使用真实 coding agent
- 多个并行 agent 在 Git worktree 中协作完成大任务
- 自托管一台服务器托管全团队的 agent 工作环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Coding agents on a server for everyone on your team. No terminal required.
> L8:  Open Habitat gives everyone on your team a real coding agent with its own Linux account, in a browser tab.
> L137: The agent is Pi.

## 星数曲线

```mermaid
xychart-beta
    title "Open-Habitat/open-habitat 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 3 --> 17
    line [4, 8, 10, 11, 12, 14, 15, 16, 16]
```

2026-12-12 4 → 2026-12-26 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `81cf2f93337a` · [字段定义](../../DATASET.md)*
