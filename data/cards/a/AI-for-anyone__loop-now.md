# AI-for-anyone/loop-now

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/AI-for-anyone/loop-now) · [官网](https://loop-now.app) · 组织维护 · 中文 README

**本地多 Agent 协作工作台：让编码 Agent 组队干活**

Loop Now 是一个本地运行的开源工作台，把用户已使用的编码 Agent CLI（Claude Code、Codex、Pi、Antigravity、Grok 或任意 ACP 命令）组织成团队协作：Manager Agent 将请求拆解为任务工作流，每步在独立 git worktree 中运行，支持并行分支、审查循环与最终开 PR。支持手机扫码配对远程访问（经 Cloudflare Tunnel），提供 macOS 桌面应用、服务器 bundle 与 Android 应用；通过插件（Node 插件宿主）扩展事件、审批、通知等能力。服务器 bundle 需机器装有 Git 与所用 Agent CLI。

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

- 支持 Claude Code、Codex、Pi、Antigravity、Grok 与任意 ACP 命令作为 Agent 运行时，可随时切换并保留对话
- 任务以 git worktree 隔离运行，支持并行步骤、合并与每任务一个 PR
- 手机扫码配对，经 Cloudflare Tunnel 远程查看任务与审批请求
- 插件系统：订阅事件、拦截动作、持有状态与密钥

## 适用场景

- 把多个付费编码 Agent 组织成团队并行开发
- 在手机上跟进任务进度并审批 Agent 请求
- 在本地以 git 工作流管理 Agent 产生的代码变更

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L25: Loop Now is a local, open-source workspace where your coding agents work as a team. Each Agent keeps its own folder
> L30: - 🤝 **Bring the agents you already pay for.** Claude Code, Codex, Pi, Antigravity, Grok, any ACP command.
> L166: A plugin is one directory whose `package.json` is the manifest. It runs in a Node plugin host next to the server a

## 星数曲线

```mermaid
xychart-beta
    title "AI-for-anyone/loop-now 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-10", "2026-12-24"]
    y-axis "stars" 21 --> 27
    line [22, 24, 25, 26, 26]
```

2026-11-25 22 → 2026-12-24 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `422ce291336d` · [字段定义](../../DATASET.md)*
