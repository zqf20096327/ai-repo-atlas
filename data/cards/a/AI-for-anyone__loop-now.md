# AI-for-anyone/loop-now

⭐ 27 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/AI-for-anyone/loop-now) · [官网](https://loop-now.app) · 组织维护 · 中文 README

**本地多 Agent 协作工作区：让编码 Agent 组队干活**

本地运行的多 Agent 工作区，将 Claude Code、Codex、Pi 等 CLI 编码 Agent 组织成团队：Manager Agent 把请求转为分步工作流，每步在独立 git worktree 中运行，支持并行分支、合并与有界评审循环，最终开 PR。Agent 使用用户自己的 CLI 登录，可随时切换运行时并交接对话；通过 QR 码配对手机远程查看与审批；提供基于 package.json 的插件扩展机制。提供 macOS 桌面应用（DMG）与 macOS/Linux 服务器 bundle，机器需自备 Git 与所需 Agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude Code、Codex、Pi、Antigravity、Grok 及任意 ACP 命令作为 Agent 运行时，可随消息切换并交接对话
- Manager Agent 将请求转为工作流：每步独立 git worktree、并行分支、评审循环、一任务一 PR
- 手机扫码配对后可远程聊天、跟进任务与审批，经 Cloudflare Tunnel 提供访问
- 插件可订阅事件、拦截行为、保存状态与密钥、调用平台 API

## 适用场景

- 把已付费的编码 Agent 组成团队，一句话拆成并行任务并走完评审与 PR 流程
- 在后台跑测试套件，完成后由 Agent 主动回报失败结果
- 出门在外用手机审批 Agent 的请求和查看任务进度
- 为多 Agent 平台编写插件接入自有通知或身份系统

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L25: Loop Now is a local, source-available workspace where your coding agents work as a team. Each Agent keeps its own f
> L27: Agents run on the CLIs you already use — Claude Code, Codex, Pi and more — with your own logins. Everything stays o
> L136: A Manager Agent turns a request into a **task**: a workflow of steps, each done by an Agent, with labelled ways fo

## 星数曲线

```mermaid
xychart-beta
    title "AI-for-anyone/loop-now 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-25", "2027-01-02"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-12-04 25 → 2027-01-02 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3c37a8dc4b03` · [字段定义](../../DATASET.md)*
