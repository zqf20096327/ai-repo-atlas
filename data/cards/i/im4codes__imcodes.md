# im4codes/imcodes

⭐ 907 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/im4codes/imcodes) · [官网](https://im.codes) · 个人维护 · 中文 README

**自托管 AI Agent IM 工作台：多机多模型统一调度与远程操控**

IM.codes 是一个自托管、源码可用、个人使用免费的 AI Agent 即时消息工作台，面向在多台机器上并行运行 5–10 个项目的开发者。通过原生 SDK 与 ACP 协议接入 18+ AI 引擎（Claude Code、Codex、Qwen、Copilot 等），提供主窗口/子窗口的任务分解与并行执行、跨供应商 Executor×Auditor 审查循环、7 天额度自动均衡与故障转移、基于 pgvector 的跨机共享记忆，以及手机端指挥中心、4K 远程桌面与 Remote Computer Use 自动化。目标设备通过 Rust 边缘二进制注册为受控节点，无需公网 IP 或端口转发。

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

- 原生 SDK/ACP 接入 18+ AI 引擎，一键切换供应商
- 7 天额度跨服务器/账户自动均衡与执行池 failover
- 跨供应商 Executor×Auditor 审查循环（git worktree 隔离）
- 手机端完整功能对等，含 4K 远程桌面与 Apple Watch 支持

## 适用场景

- 在多台机器上并行管理多个编码/运维项目的 AI 会话
- 多账户额度不均时自动分配任务到低用量主机
- 离开工位后用手机派发任务、审批并远程操作电脑
- 跨供应商交叉审查以发现代码中的 P0 缺陷

## 场景标签

`多智能体` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: IM.codes is a **self-hosted, source-available, completely free for personal use** **AI Agent IM** workbench built a
> L41: ### 1. Running 5–10 parallel projects turns into 30 chaotic terminal and chat windows

## 星数曲线

```mermaid
xychart-beta
    title "im4codes/imcodes 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 889 --> 973
    line [965, 966, 965, 897, 896, 898, 901, 904, 907, 907]
```

2026-11-30 965 → 2026-12-29 907（-58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `cdd9dda70816` · [字段定义](../../DATASET.md)*
