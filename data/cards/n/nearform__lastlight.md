# nearform/lastlight

⭐ 54 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nearform/lastlight) · [官网](https://lastlight.dev) · 组织维护

**自托管 AI agent 工厂：自动维护 GitHub 仓库的 agent 运行平台**

Last Light 是一个自托管的软件工厂系统，内含一个维护 GitHub 仓库的 AI agent，执行 issue 分诊、PR 审查、仓库健康监控，并通过 Architect→Executor→Reviewer 的开发周期构建功能。底层构建于 agentic-pi（工作流阶段）与 pi-ai（进程内聊天）之上，TypeScript harness 负责 webhook 接收、cron 调度与进程管理。通过 LASTLIGHT_MODEL 指向 pi-ai 支持的任意 provider/model（15+ 家，支持 API key 或 Codex/Claude Pro/Copilot 订阅 OAuth 登录）。部署支持 npx 向导、docker compose 或原生 systemd/gondolin 沙箱路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Architect→Executor→Reviewer 开发周期自动化 GitHub 仓库维护
- provider 无关：pi-ai 支持 15+ 模型服务商，含订阅 OAuth 登录
- gondolin QEMU micro-VM / Docker / 无隔离三种沙箱模式
- npx lastlight setup 向导一键搭建含 GitHub App、TLS 与 Slack 集成的部署

## 适用场景

- 让 agent 自动分诊 issue、审查 PR、监控仓库健康
- 自托管一套具备审批与沙箱隔离的自动化开发流水线
- 通过 CLI 管理和调试远程 agent 实例（无需 SSH）

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: An AI agent that maintains GitHub repositories: triaging issues, reviewing PRs, monitoring repo health, and building
> L10: Built on agentic-pi (workflow phases) and `@earendil-works/pi-ai` (in-process chat) with a lightweight TypeScript h

## 星数曲线

```mermaid
xychart-beta
    title "nearform/lastlight 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 46 --> 55
    line [47, 48, 49, 51, 52, 53, 54, 54]
```

2026-11-19 47 → 2026-12-18 54（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cc7ecf812d29` · [字段定义](../../DATASET.md)*
