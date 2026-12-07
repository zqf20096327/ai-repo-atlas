# 1jehuang/jcode

⭐ 22,354 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/1jehuang/jcode) · [官网](https://jcode.sh) · 个人维护

**Rust 编写的多 agent 编程代理运行器：并行跑数十个 agent**

以终端 TUI 形式运行的编程 agent 工具，主打在同一仓库内并行运行数十个 agent 会话，附加会话内存开销低。Swarm 机制由服务器管理同仓库多 agent 协作：文件冲突通知、agent 间 DM/广播消息、agent 可自主孵化子 agent 组成主从结构。支持 Claude OAuth 与 OpenAI Codex OAuth 等多种 provider，提供自开发模式让 agent 修改自身源码并热重载，含 token 优化与 KV cache。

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

- 同仓库多 agent Swarm 协作：冲突通知、消息通道、自动管理
- agent 可通过 swarm tool 自主孵化并行 worker
- 支持 Claude OAuth 与 OpenAI Codex OAuth 等多 provider
- 自开发模式：agent 编辑、构建、测试自身源码并重载二进制

## 适用场景

- 在大型代码库并行开多个 agent 会话分头改代码
- 让多个 agent 协作处理同一仓库且自动解决编辑冲突
- 长时间多会话工作流下控制内存占用

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  High-performance coding agents.
> L83: Spawn two or more agents in the same repo, and they will automatically be managed by the server to allow native col
> L89: Supports a wide range of providers, including Claude OAuth and OpenAI Codex OAuth.

## 星数曲线

```mermaid
xychart-beta
    title "1jehuang/jcode 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 21066 --> 22471
    line [21183, 21618, 21683, 21701, 21727, 21753, 21774, 21794, 21821, 21855, 21890, 21914, 21945, 21972, 21987, 22010, 22045, 22076, 22105, 22129, 22156, 22182, 22227, 22283, 22306, 22327, 22354]
```

2026-11-07 21,183 → 2026-12-07 22,354（+1,171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `2cb8ccae1f97` · [字段定义](../../DATASET.md)*
