# AI-for-anyone/loop-now

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/AI-for-anyone/loop-now) · [官网](https://loop-now.app) · 组织维护 · 中文 README

**本地运行的多 Agent 协作工作台：让多个编码 Agent 组队干活**

本地开源工作台，把多个编码 Agent 组织成团队：Manager 将请求拆成任务工作流，各步骤在独立 git worktree 运行，支持并行分支、评审循环与每任务一个 PR。Agent 跑在用户已安装的 CLI（Claude Code、Codex、Pi 等）上，用用户自己的登录；手机通过二维码配对与 Cloudflare Tunnel 远程访问，可聊天、审批。提供 macOS Apple silicon 桌面应用与 macOS/Linux 服务器包（自带 Node），需本机安装 Git 与对应 Agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Manager 生成任务工作流，步骤独立 git worktree、可并行、有界评审循环、一任务一 PR
- Agent 跑在 Claude Code/Codex/Pi/ACP 等用户自有 CLI，可在任意消息处切换并延续对话
- 手机二维码配对，经 Cloudflare Tunnel 从远程查看与审批
- 插件系统：事件订阅、hook、状态与密钥、平台 API 调用

## 适用场景

- 把一个开发需求拆成多 Agent 并行工作流并出 PR
- 在手机上跟进任务、审批 Agent 请求
- 在同一工作台切换不同编码 Agent CLI 而保留对话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L25: Loop Now is a local, open-source workspace where your coding agents work as a team. Each Agent keeps its own folder
> L30: - 🤝 **Bring the agents you already pay for.** Claude Code, Codex, Pi, Antigravity, Grok, any ACP command.
> L118: |**Claude Code, Codex, Pi**|The CLI installed on your computer, with your own login, subscription and configuratio

## 星数曲线

```mermaid
xychart-beta
    title "AI-for-anyone/loop-now 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-27 24 → 2026-12-26 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `339ee80d31fb` · [字段定义](../../DATASET.md)*
