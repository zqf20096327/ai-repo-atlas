# useagenthq/useagent

⭐ 482 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/useagenthq/useagent) · [官网](https://app.useagent.org) · 组织维护

**自托管的 Devin 开源替代：给编码 agent 隔离云工作区**

UseAgent 为 Claude Code、Codex、OpenCode 和 Pi 四个编码 agent 提供隔离的 Linux 沙盒工作区，每个线程有独立终端与浏览器，产出 pull request 与文件。功能包括审批门控、Bot 常驻任务、定时例程、工件文件管理、GitHub 导入技能、团队 wiki 与记忆。所有运行步骤以 append-only 日志存于 Postgres，可重放；密钥保存在控制平面不进入沙盒。可托管使用，也可 Docker Compose 或源码自托管（AGPL-3.0，alpha 阶段）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四个 agent（Claude Code/Codex/OpenCode/Pi）共享统一事件格式，切换不丢上下文
- 每线程隔离 Linux 计算机，全程命令可见可接管
- 审批门控：风险操作等待用户批准，一次性能力绑定参数
- Postgres 事件日志记录每步工具调用与审批，可重放

## 适用场景

- 让 agent 修 bug 并直接产出 pull request
- 把研究、做表、建网站等任务交给带审批的 agent 线程
- 在 Slack 中 @机器人 查询仓库变更与生成周报
- 在自有服务器上运行 agent 工作区并保留完整运行记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  UseAgent gives Claude Code, Codex, OpenCode and Pi a computer of their own.
> L99:  How UseAgent fits together: work from the web app, Slack, email, the API or a schedule enters the control plane on
> L109: - **Four agents, one workspace.** Claude Code, Codex, OpenCode and Pi share one

## 星数曲线

```mermaid
xychart-beta
    title "useagenthq/useagent 星数(近 23 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 355 --> 493
    line [383, 386, 366, 374, 379, 380, 383, 386, 387, 392, 393, 371, 372, 373, 376, 377, 378, 380, 375, 374, 375, 482, 482]
```

2026-11-01 383 → 2026-12-04 482（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e006f153e89b` · [字段定义](../../DATASET.md)*
