# agentichacker/hackerai

⭐ 10 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/agentichacker/hackerai) · [官网](https://hackerai.sh) · 组织维护

**把多个编程 agent 汇入同一界面的开源控制台**

HackerAI 是面向编程 agent 的开源控制平面：运行用户本机已安装并登录的 agent（Claude Code、Codex、Cursor、OpenCode、Grok Build、Antigravity、Kiro 等，以及任意 ACP agent），在桌面、网页与手机提供统一界面；可在会话中途切换模型、让不同 agent 接力任务，每个线程可用独立 Git worktree 并一键提交、推送、开 PR；默认支持远程访问（局域网、Tailscale 或 HackerAI Connect）。不转售 token，需用户自备订阅或 API key，且本机须至少装好一个已登录的 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个界面驱动本机已安装登录的多个编程 agent，支持任意 ACP agent
- 会话中途切换模型、Claude 可将任务交给 Codex 接力
- 每线程独立 Git worktree，一键 commit/push/开 PR
- 桌面、Web、手机共享同一服务端的线程；MIT 许可、可自托管

## 适用场景

- 在同一界面管理 Claude Code、Codex 等多个编程 agent
- 在笔记本上开始的会话从浏览器或手机继续
- 远程驱动另一台机器上的 agent 处理编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: **HackerAI is the open-source control plane for coding agents.** It runs the agents already installed and signed in
> L27: It works with Claude Code, Codex, Cursor, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, and any ACP a

## 星数曲线

```mermaid
xychart-beta
    title "agentichacker/hackerai 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 5, 9, 10, 10]
```

2026-12-23 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `319659bbd7d4` · [字段定义](../../DATASET.md)*
