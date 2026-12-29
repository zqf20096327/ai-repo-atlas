# worklyn-ai/worklyn

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/worklyn-ai/worklyn) · [官网](https://www.worklyn.team) · 组织维护

**自托管平台：让 AI 代理团队规划、构建、审查代码，人做最终批准**

TypeScript 编写的自托管开源平台，将 Claude Code、Codex、Gemini CLI 等编码 AI 组成代理团队：管理代理规划任务，后端/前端/QA/安全等专职代理并行工作，AI 审查者逐行审查并做安全检查，所有合并与发布需人工批准（应用内或 Telegram 一键批准）。支持自有机器作为 worker 运行代理、对接 GitHub/GitLab/Jira/Linear 等 MCP 工具、定时与 webhook 自动化，输出为本人 git 账号的 pull request。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理代理规划 + 专职代理并行构建 + AI 审查与安全检查的流水线
- 人工批准闸门：计划、逐行变更、合并发布均需批准，可经 Telegram 操作
- 支持 Claude Code、Codex、Gemini CLI、Antigravity CLI、Copilot CLI 与 OpenCode 混合调度
- 提供 npm、Docker（含 server 镜像与 Compose）、Windows/Linux 安装包与源码运行

## 适用场景

- 让代理团队在自有机器上协作完成开发任务并由人工把关合并
- 通过 Telegram 在移动端批准代理的阶段性产出
- 团队自托管代理服务器并配置 HTTPS/Tailscale 远程访问

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Your AI software team: Claude Code, Codex and Gemini CLI plan, build and test. You approve every step.
> L39: - **Every AI you have.** Claude Code, Codex, Gemini CLI, Antigravity CLI, GitHub Copilot CLI, and any other model t
> L41: - **Your machines, your code.** Self-hosted and open source. Every PC, laptop or server you add runs agents; work s

## 星数曲线

```mermaid
xychart-beta
    title "worklyn-ai/worklyn 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-12 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e7a702995f44` · [字段定义](../../DATASET.md)*
