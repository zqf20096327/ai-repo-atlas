# las7/HakoVM

⭐ 30 · Swift · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/las7/HakoVM) · 个人维护

**macOS 上的 microVM 沙箱：为 AI agent 提供一次性隔离运行环境**

基于 Apple Containerization 框架构建的 Swift 运行时，从任意 OCI 镜像在约 300 ms 启动硬件隔离的 Linux microVM，单条命令约 10 ms 执行后销毁；无守护进程、无需 root，默认无网卡。提供 CLI、MCP server、Python 客户端三种接入方式，支持 commit 分层镜像快照、virtiofs 只读挂载，并内置防逃逸守卫（清除指向挂载区外的链接、恢复 git hooks 等配置）。仅支持 Apple Silicon 与 macOS 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 OCI 镜像约 300 ms 启动一次性 microVM，单命令约 10 ms
- MCP server、Claude Code hook、Python 客户端三种 agent 集成方式
- commit 分层镜像：离线复用已装依赖，写时复制克隆
- 挂载区守卫：清除 guest 写入的逃逸链接并恢复 git 配置/hooks

## 适用场景

- 给 coding agent 一个不碰本机的隔离 shell
- RL 环境与评测：每个 episode 从镜像克隆全新 VM，防作弊判分
- 打开不可信文件或运行来历不明的安装脚本

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L3:  Firecracker-class microVMs for macOS. Built for AI agents.
> L61: Give the agent a shell that is not your Mac. Three integrations, all in
> L65: # MCP: any MCP client gets hako_run plus persistent sandbox tools

## 星数曲线

```mermaid
xychart-beta
    title "las7/HakoVM 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-04", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 19 --> 31
    line [20, 21, 22, 23, 24, 25, 27, 29, 30, 30]
```

2026-11-27 20 → 2026-12-26 30（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `63bff322472e` · [字段定义](../../DATASET.md)*
