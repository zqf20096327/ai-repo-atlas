# 1jehuang/jcode

⭐ 22,384 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/1jehuang/jcode) · [官网](https://jcode.sh) · 个人维护

**面向重负载多智能体开发流程的 Rust 编码代理工具**

用 Rust 编写的编码代理运行框架，核心机制是在同一仓库内并行运行数十个 agent，由服务端统一管理：当 agent B 已读取的文件被 agent A 修改时，服务端通知 B，支持 diff 核查与消息互通（单发、广播、仓库内广播），冲突由系统自动处理。agent 可通过 swarm 工具自主生成协作团队，将自己转为协调者、生成者为 worker。支持 Claude OAuth 与 OpenAI Codex OAuth，提供 self-dev 模式让 agent 修改自身源码并重载二进制。提供 macOS/Linux shell 脚本与 Windows PowerShell 安装方式，自动选择 x64/ARM64。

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

- 同一仓库并行数十个 agent，附加会话内存开销低（README 基准数据约 3.3 MB/会话）
- 服务端管理的 swarm 协作：文件变更通知、agent 间消息与冲突处理
- 支持 Claude OAuth 与 OpenAI Codex OAuth 接入
- self-dev 模式：agent 可编辑、构建、测试自身源码并热重载

## 适用场景

- 在同一代码仓库中并行运行多个编码 agent 处理任务
- 让多个 agent 自动协调避免彼此的编辑冲突
- 在低内存机器上运行大量 agent 会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  High-performance coding agents.
> L92: Spawn two or more agents in the same repo, and they will automatically be managed by the server to allow native col
> L98: Supports a wide range of providers, including Claude OAuth and OpenAI Codex OAuth.

## 星数曲线

```mermaid
xychart-beta
    title "1jehuang/jcode 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 21545 --> 22427
    line [21618, 21683, 21701, 21727, 21753, 21774, 21794, 21821, 21855, 21890, 21914, 21945, 21972, 21987, 22010, 22045, 22076, 22105, 22129, 22156, 22182, 22227, 22283, 22306, 22327, 22354, 22354]
```

2026-11-08 21,618 → 2026-12-08 22,354（+736）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0fbeddeeec18` · [字段定义](../../DATASET.md)*
