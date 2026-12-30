# nearform/lastlight

⭐ 55 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/nearform/lastlight) · [官网](https://lastlight.dev) · 组织维护

**自托管的 GitHub 仓库维护 AI agent（triage/评审/构建）**

以 MIT 许可自托管运行，通过 GitHub App 接入，对受管仓库执行 issue 分类、PR 评审、仓库健康监控，并按 Architect → Executor → Reviewer 流程构建功能。基于 agentic-pi 工作流阶段与 pi-ai 进程内聊天，外层为轻量 TypeScript harness，负责 webhook 接入、cron 调度与进程管理。模型经 LASTLIGHT_MODEL 指向 pi-ai 支持的任意 provider/model，运行环境提供 docker/gondolin/none 三种沙箱后端，生产部署采用 docker compose 栈，部署专属配置存放于 instance/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Architect → Executor → Reviewer 三阶段开发循环
- 通过 pi-ai 支持 15+ 模型 provider，并支持 Codex/Claude Pro/Copilot 三种订阅 OAuth 登录
- npx lastlight setup 交互式向导生成部署 overlay 并可启动 Docker 栈
- CLI 触发任务并经 admin API 运维实例（workflow/session/登录/重启）

## 适用场景

- 让 AI agent 自动分类与响应仓库 issue
- 对 PR 做自动评审与仓库健康监控
- 在自有服务器上自托管一套代码维护流水线

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: An AI agent that maintains GitHub repositories: triaging issues, reviewing PRs, monitoring repo health, and building
> L10: Built on agentic-pi (workflow phases) and `@earendil-works/pi-ai` (in-process chat) with a lightweight TypeScript h
> L45: 4. **Model provider + API key** — pick from any of pi-ai's 15+ supported

## 星数曲线

```mermaid
xychart-beta
    title "nearform/lastlight 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-27", "2026-12-30"]
    y-axis "stars" 47 --> 56
    line [48, 49, 51, 52, 53, 54, 55, 55]
```

2026-12-01 48 → 2026-12-30 55（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `64c4be3b79ff` · [字段定义](../../DATASET.md)*
