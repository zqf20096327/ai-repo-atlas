# 1jehuang/jcode

⭐ 22,677 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/1jehuang/jcode) · [官网](https://jcode.sh) · 个人维护

**Rust 编写的编码 agent 运行器：低内存并行运行大量 agent**

用 Rust 编写的终端编码 agent 工具（TUI/CLI），主打在同一机器上并行运行数十个 agent 会话，README 给出每新增会话约 3.3 MB RAM、首输入 19.1 ms 的自测数据。提供 Swarm 机制：同仓库多 agent 由服务器统一管理，冲突自动通知、支持 agent 间私信与广播，agent 也可自主生成子团队并行分工。支持 Claude OAuth 与 OpenAI Codex OAuth 等多种 provider，支持视频输入附件与 self-dev 模式（agent 修改自身源码后重载二进制）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 100,44 位贡献者
- 涨星:近 1 天 **+62**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 531,938(100 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:—

## 能力要点

- Swarm 多 agent 协作：文件冲突通知、DM/广播消息、自主组队并行分工
- 低内存开销的并行会话（自测每新增会话约 3.3 MB RAM）
- 支持 Claude OAuth、OpenAI Codex OAuth 等多种 provider
- self-dev 模式：agent 可编辑、构建、测试自身源码并热重载

## 适用场景

- 在同一代码仓库并行运行多个编码 agent 协作开发
- 在本地终端低成本管理大量并发 agent 会话
- 让 agent 自主拆分任务并行完成工作

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  High-performance coding agents.
> L8:  Run dozens of agents in parallel without melting your machine. More agents, less RAM, no lag.
> L94: Spawn two or more agents in the same repo, and they will automatically be managed by the server to allow native col

## 星数曲线

```mermaid
xychart-beta
    title "1jehuang/jcode 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 21813 --> 22745
    line [21890, 21914, 21945, 21972, 21987, 22010, 22045, 22076, 22105, 22129, 22156, 22182, 22227, 22283, 22306, 22327, 22354, 22384, 22434, 22468, 22519, 22544, 22583, 22616, 22633, 22668]
```

2026-11-19 21,890 → 2026-12-18 22,668（+778）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `060e54ebf291` · [字段定义](../../DATASET.md)*
