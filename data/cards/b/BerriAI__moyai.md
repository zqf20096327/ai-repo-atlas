# BerriAI/moyai

⭐ 382 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管后台编码代理平台：在自有集群上运行多种 coding harness**

在用户自己的 Kubernetes 集群中以隔离沙箱运行编码 harness（Claude Code、Codex、OpenCode、GitHub Copilot 等）的平台。会话可从 Web、Slack、Teams、webhook 或定时自动化触发；每个会话拥有独立沙箱（含 shell、git 与工作区检查点），任务通过 Temporal 在后台执行，断开后可恢复。模型调用经 LiteLLM 网关并携带用户/团队/会话归因；支持 Okta/Entra ID SSO 与工作负载身份短期凭证。部署脚本一键安装，另有 macOS 桌面应用与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种 harness 一平台运行，支持 !harness 与 !model 中途切换
- 沙箱隔离、工作区检查点与基于 Temporal 的断线恢复执行
- 模型调用经 LiteLLM 网关并带 user/team/session/trace 归因
- Computer 功能可实时查看并接管沙箱桌面

## 适用场景

- 在自有 Kubernetes 集群上运行后台编码代理任务
- 在 Slack/Teams 中提及即可发起并同步编码会话
- 团队按用户/团队维度归因与审计模型调用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ### Self-hosted coding agents for background work.
> L5: Moyai runs coding harnesses (**Claude Code, Codex, Hermes, OpenCode, Pi, GitHub Copilot, and custom ACP harnesses**)
> L23: - **Any harness, one platform.** Run Claude Code, Codex, Hermes, OpenCode, Pi, GitHub Copilot, or your own ACP adap

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 351 --> 384
    line [353, 355, 358, 359, 360, 362, 365, 368, 369, 370, 376, 377, 379, 378, 379, 381, 382, 382]
```

2026-11-29 353 → 2026-12-28 382（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2c4585ad3bbd` · [字段定义](../../DATASET.md)*
