# 1jehuang/jcode

⭐ 23,933 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/1jehuang/jcode) · [官网](https://jcode.sh) · 个人维护

**Rust 编写的编码 agent 运行框架：并行多 agent 开发工作流**

以 Rust 编写的终端编码 agent 工具：通过单一共享后台进程在同一仓库并行运行多个 agent，附带 Swarm 机制让 agent 互相通知文件冲突、互发消息，并支持 agent 自主生成子 agent 团队并行完成任务。支持多种提供商（含 Claude OAuth 与 OpenAI Codex OAuth）接入，支持视频输入与内联图像/LaTeX 渲染、会话恢复菜单。安装提供 macOS/Linux 与 Windows 一键脚本，可切换稳定/预发布更新通道。README 附带按会话内存占用与启动延迟的自测基准数据。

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

- 单一共享后台进程并行运行多个 agent（附加会话内存中位数 0.67 MiB）
- Swarm 机制：agent 间冲突通知、DM/广播消息、自主生成子 agent 团队
- 支持 Claude OAuth 与 OpenAI Codex OAuth 等多种提供商
- Self-dev 模式：agent 可编辑、构建、测试自身源码并热重载

## 适用场景

- 在同一仓库并行运行多个编码 agent 并自动处理文件冲突
- 让主 agent 自主拆解任务、生成并行工作的子 agent
- 在终端内以低资源占用运行多个会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  High-performance coding agents.
> L8:  Run agents in parallel with one shared background process.
> L113: Spawn two or more agents in the same repo, and they will automatically be managed by the server to allow native co

## 星数曲线

```mermaid
xychart-beta
    title "1jehuang/jcode 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 21818 --> 24125
    line [22010, 22045, 22076, 22105, 22129, 22156, 22182, 22227, 22283, 22306, 22327, 22354, 22384, 22434, 22468, 22519, 22544, 22583, 22616, 22633, 22668, 22677, 22727, 22963, 23405, 23701, 23933]
```

2026-11-25 22,010 → 2026-12-24 23,933（+1,923）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `33c40c70357d` · [字段定义](../../DATASET.md)*
