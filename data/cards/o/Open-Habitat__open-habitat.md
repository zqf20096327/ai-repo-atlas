# Open-Habitat/open-habitat

⭐ 16 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Open-Habitat/open-habitat) · [官网](https://open-habitat.ai) · 个人维护 · 中文 README

**团队自托管的 coding agent 网页宿主，人人一个浏览器终端**

在自有 Linux 服务器上为团队每个成员提供独立 Linux 账户下的编码代理，通过浏览器使用，无需本地终端与安装。管理员一人完成服务器部署，成员登录即可让代理运行命令、编辑文件、操作 Git，支持关闭标签后代理继续运行、任务中途插入指令、基于 Git worktree 的多 worker 分工，并可接入邮件/日历/文件数据源。使用需自行准备 Ubuntu 24.04 服务器、DNS/TLS 与模型账号，当前为 0.1.x 预发布。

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

- 每个成员独立 Linux 账户与代理，浏览器即用，支持手机
- 内置 worker 基础设施：大任务拆分到多个 Git worktree
- 代理在服务器上运行，关闭标签后继续工作，可随时插话转向
- 自托管、无云端中继，浏览器终端/VS Code/SSH 与会话同源

## 适用场景

- 让团队非工程成员也能用浏览器驱动的编码代理
- 在一台服务器上并行跑多个代理处理不同仓库任务
- 接入自己的 ChatGPT/Claude 订阅或 API key 供团队使用

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8:  Open Habitat gives everyone on your team a real coding agent with its own Linux account, in a browser tab.
> L137: The agent is Pi.
> L194: - **One server, one agent.** Ubuntu 24.04 only, and browser conversations

## 星数曲线

```mermaid
xychart-beta
    title "Open-Habitat/open-habitat 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-29"]
    y-axis "stars" 3 --> 17
    line [4, 8, 10, 11, 12, 14, 15, 16, 16]
```

2026-12-12 4 → 2026-12-29 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `68f07a6f28f4` · [字段定义](../../DATASET.md)*
