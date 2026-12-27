# im4codes/imcodes

⭐ 907 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/im4codes/imcodes) · [官网](https://im.codes) · 个人维护 · 中文 README

**自托管 AI Agent IM 工作台：多机调度与审计多个编码代理**

自托管的 AI Agent 即时通讯工作台，面向同时在多台机器上运行 5–10 个并行项目的开发者。核心机制：主窗口分解任务并派生共享记忆的子窗口；跨厂商 Executor×Auditor 审计循环输出 PASS/REWORK 判定；跨服务器 7 天配额自动均衡；pgvector 结构化记忆跨机器同步；手机端派发任务并按需开启 4K 远程桌面。个人 source-available 项目，无 SLA，官方建议自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SDK-native 接入 18+ 提供方（Claude Code、Codex、Grok、DeepSeek、Qwen 等）
- 跨厂商 Executor×Auditor 配对审计与共享资源锁
- 7 天配额跨服务器/多 OS 用户自动均衡与执行池 failover
- Rust 边缘二进制实现 NAT 穿透远程控制与桌面自动化

## 适用场景

- 同时管理多个仓库和编码代理，避免终端/聊天窗口混乱
- 多账号配额不均时自动把任务路由到低用量主机
- 出差时用手机派发任务、审批决策并远程操作桌面
- 让一个厂商的模型审计另一个厂商的产出

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: IM.codes is a **self-hosted, source-available, completely free for personal use** **AI Agent IM** workbench built a
> L40: **Solution:** State your goal once in chat — your **Main Window (Brain)** reads context, decomposes tasks, and spaw
> L104: > **Self-hosting is strongly recommended.** The shared instance at `app.im.codes` is for testing only — it comes w

## 星数曲线

```mermaid
xychart-beta
    title "im4codes/imcodes 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 889 --> 973
    line [965, 966, 965, 897, 896, 898, 901, 904, 907]
```

2026-11-28 965 → 2026-12-27 907（-58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `5644d1401d37` · [字段定义](../../DATASET.md)*
