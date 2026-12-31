# raphaeltm/simple-agent-manager

⭐ 76 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/raphaeltm/simple-agent-manager) · [官网](https://www.simple-agent-manager.org/) · 个人维护

**在自有云 VM 上并行管理多个编码 agent 的编排平台**

自托管的多编码 agent 编排平台：在用户自己的云账户 VM 上为每个任务分配独立 agent 与 dev container，支持 lead agent 通过 dispatch_task 等工具启动、通信、等待与停止 helper agent，并可按依赖关系执行多步 workflow。支持 Claude Code、Codex、Gemini CLI 等多种 agent 混用于同一项目，会话在浏览器或手机端可视与应答，可由计划任务、GitHub 事件和 webhook 自动触发。控制面运行在 Cloudflare Workers 上，部署通过 GitHub Actions 完成，需 Workers Paid 计划（每月 5 美元起）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- lead agent 可启动/通信/等待/停止 helper agent 的多级编排
- 每个任务在用户自有 VM 上获得独立 dev container 与分支
- 支持 Claude Code、Codex、Gemini CLI 等多种 agent 混用并以 profile 选择
- Schedules、GitHub events、webhooks 自动触发 agent 任务

## 适用场景

- 在自有云上并行跑多个编码 agent 而不占用本地笔记本资源
- 把一个开发任务自动拆分给多个 agent 并行完成并汇总审查
- 用手机查看并回复各个 agent 的提问与任务状态
- 设置夜间依赖巡检、新 issue 处理等自动触发的 agent 任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Run a fleet of coding agents on your own cloud.
> L43: The lead does this with tools SAM gives its agents:

## 星数曲线

```mermaid
xychart-beta
    title "raphaeltm/simple-agent-manager 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-19", "2026-12-28", "2026-12-31"]
    y-axis "stars" 72 --> 77
    line [73, 74, 75, 76, 76]
```

2026-12-02 73 → 2026-12-31 76（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `bc72fbacdd8e` · [字段定义](../../DATASET.md)*
