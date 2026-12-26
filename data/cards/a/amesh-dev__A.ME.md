# amesh-dev/A.ME

⭐ 124 · JavaScript · 推送 2026-12-24 · [GitHub](https://github.com/amesh-dev/A.ME) · [官网](https://amesh.dev) · 组织维护 · 中文 README

**多机 AI 编码 agent 控制面：统一调度 Claude Code/Codex/Antigravity**

本地优先的控制面软件，把用户自有机器（MacBook、Mac mini、Linux 服务器）组成 agent 网格，直接执行本地已认证的 Claude Code、Codex、Antigravity CLI，复用现有订阅且不加价。提供协调 bot 拆分任务到隔离 Git worktree 的并行执行、跨主机配额感知与模型分层路由、cron 常驻 bot 与 `SOUL.md` 热记忆、一键会话交接。移动端经 Cloudflare Durable Objects 中继以 X25519+Ed25519 E2EE 接入，支持本地 SenseVoice/Whisper 语音转写。Intel Mac 与 Windows 尚在路线图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨多台机器的 agent 网格与隔离 Git worktree 并行执行
- 配额感知与 fast/standard/hard 模型分层路由
- Zero-VPN 移动端 E2EE 控制（X25519+Ed25519，Cloudflare Free Plan 中继）
- 内置本地 SenseVoice/Whisper 语音转写，无云端语音 API 费用

## 适用场景

- 把闲置的 Mac mini/Linux 机器纳入 agent 网格绕过单机限额
- 合盖后把进行中的编码会话一键交接给常驻主机
- 通过手机端加密语音指令查看进度并一键批准阻塞项

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13:  Local-first multi-machine AI coding agent control plane uniting Claude Code , OpenAI Codex , and Antigravity acros
> L52:     D["A.ME Desktop (macOS)<br/>Neural Swarm · Side Chat · Audit"] <--> CP["Control Plane (Rust / Axum / SQLite)<br
> L124:  Claude Code &nbsp;

## 星数曲线

```mermaid
xychart-beta
    title "amesh-dev/A.ME 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 120 --> 125
    line [121, 123, 124, 124]
```

2026-12-21 121 → 2026-12-26 124（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9a67e0752518` · [字段定义](../../DATASET.md)*
