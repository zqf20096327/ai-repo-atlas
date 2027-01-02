# useagenthq/useagent

⭐ 1,085 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/useagenthq/useagent) · [官网](https://useagent.org) · 组织维护

**自托管的编码 agent 云工作区：给 Claude Code 等隔离沙箱**

为 Claude Code、Codex、OpenCode、Pi 四个编码 agent 提供隔离 Linux 沙箱的工作区平台：每个线程配备带终端与浏览器的独立计算机，运行过程可见、可接管，产出 pull request 与文件。支持 Slack/邮件/API/定时任务入口、审批门控、技能导入与 wiki 上下文；密钥留在控制平面不进入沙箱。以 AGPL-3.0 开源，可用托管版或 Docker Compose / 源码自托管，声明为 alpha 软件。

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

- 四个 agent 共用一套线程、文件与记忆格式，可互换引擎
- 审批门控：风险步骤等待一次性授权才执行
- Postgres append-only 事件日志记录每步工具调用，可回放
- 密钥 write-only 保存于服务器，凭据不进入 agent 沙箱

## 适用场景

- 自托管一个给编码 agent 用的隔离云工作区
- 通过 Slack 或 API 把修 bug、写报告类任务交给 agent 并取回 PR
- 为仓库配置定时 bot，每周自动生成 changelog

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  UseAgent gives Claude Code, Codex, OpenCode and Pi a computer of their own.
> L109: - **Four agents, one workspace.** Claude Code, Codex, OpenCode and Pi share one
> L104: server and never enter the agent's computer, and sandboxes come from Daytona,

## 星数曲线

```mermaid
xychart-beta
    title "useagenthq/useagent 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 423 --> 1139
    line [482, 494, 495, 497, 498, 502, 503, 504, 507, 517, 523, 527, 531, 659, 852, 1008, 1017, 1026, 1041, 1051, 1058, 1061, 1071, 1077, 1080, 1080]
```

2026-12-04 482 → 2027-01-02 1,080（+598）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5b56c9d253b1` · [字段定义](../../DATASET.md)*
