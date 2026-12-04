# Tencent/LoopForge

⭐ 6,249 · Go · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Tencent/LoopForge) · [官网](https://loopforge.cn) · 组织维护 · 中文 README

**自托管的 coding agent 交付编排平台：LOOP 工作流+人工审批门**

腾讯开源的自托管工作区，团队通过聊天与多个编码 agent 协作交付软件：Main Bot 在 Docker 沙箱中检出仓库、按项目角色分派任务并提交 PR；可复用的交付流程保存为 LOOP，由 Agent、Script、Human-gate 与子 LOOP 节点顺序执行，支持条件路由、暂停重试、从任意节点重跑。以 Compose 部署 GHCR 镜像运行，含 MySQL 服务与内置沙箱，服务监听 8090 端口，首个注册账号为管理员。MIT 许可，支持 GitHub/GitLab/Gitea 等 Git 主机与企业微信通知。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Main Bot 对话工作区与可复用 LOOP 工作流两种工作方式
- 10 个编码 agent CLI 作为执行器（CodeBuddy/Codex/Claude Code/Cursor CLI 等）
- 人工审批门可打回指定步骤、暂停/接管运行中的 LOOP
- 内置 ghcr.io 与南京大学镜像的摘要校验回退机制

## 适用场景

- 团队用编码 agent 以固定阶段和签核流程交付需求
- 在自建服务器上隔离运行 agent 并保留节点日志与工件
- 通过审批门控制哪些代码可以合并

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: **LoopForge** is a self-hosted workspace where your team ships software with coding agents. Describe what you need 
> L26: Coding-agent CLIs do the work: CodeBuddy, Codex, Claude Code, OpenCode, Cursor CLI, Antigravity, Kimi Code, Pi, Dee
> L33: |How it runs|Main Bot opens a conversation workspace (a Docker sandbox with your repos) on demand and calls project

## 星数曲线

```mermaid
xychart-beta
    title "Tencent/LoopForge 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 6977
    line [74, 63, 154, 217, 310, 527, 666, 812, 1368, 2317, 3065, 3786, 4046, 5259, 5495, 5644, 5874, 6091, 5993, 6084, 6135, 6175, 6349, 6106, 6249]
```

2026-11-01 74 → 2026-12-04 6,249（+6,175）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `24dee93ca82c` · [字段定义](../../DATASET.md)*
