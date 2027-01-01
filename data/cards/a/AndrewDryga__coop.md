# AndrewDryga/coop

⭐ 101 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AndrewDryga/coop) · [官网](https://coop.dryga.com/) · 个人维护

**在受限沙箱中运行编程 agent，隔离密钥与文件**

co:op 将 Claude Code、Codex、Antigravity CLI、Grok CLI 或 OpenRouter 模型运行在容器沙箱中，隔离用户主目录、SSH 密钥、.env 等机密文件，并通过白名单过滤网络出口。编排器提供任务队列，多 agent 可跨 provider 接力处理数百个任务并互相评审；支持一台控制器调度多台机器上的分布式 worker；另有 Mac 桌面应用管理盒、网络权限、预设与账户用量。安装需 Git 与容器运行时（Docker 或 Apple Container），提供 macOS 安装包与 curl 安装脚本，也可从源码构建单个静态二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 容器沙箱隔离机密文件、SSH 密钥与其他仓库，网络白名单过滤（eBPF 与挂载保护）
- 任务队列编排：跨 provider 多 agent 循环执行、互相评审、用量限额自动切换账户
- 分布式 agent：单控制器向多主机 worker 派发任务
- Mac 应用与 CLI 共享项目、账户与任务队列

## 适用场景

- 让编程 agent 隔夜处理任务队列而无需逐条审批命令
- 在包含敏感基础设施的机器上运行 agent 而不暴露密钥
- 在多台机器上调度 agent worker 执行任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Run Claude Code, Codex, Antigravity CLI, Grok or models from OpenRouter in a sandbox that keeps your secret files, S
> L36: co:op runs the agent in a box, a container with a private copy of your project. Your home folder,
> L127: You need Git and a container runtime.

## 星数曲线

```mermaid
xychart-beta
    title "AndrewDryga/coop 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-22", "2027-01-01"]
    y-axis "stars" 99 --> 102
    line [100, 101, 101]
```

2026-12-03 100 → 2027-01-01 101（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `0b1f6a9056f3` · [字段定义](../../DATASET.md)*
