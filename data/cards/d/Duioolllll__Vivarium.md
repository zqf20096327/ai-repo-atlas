# Duioolllll/Vivarium

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Duioolllll/Vivarium) · 个人维护 · 中文 README

**为并行 AI 编码代理做内存预留与准入控制的 Linux/WSL2 守护进程**

作者因在 WSL2 上并行运行多个编码代理反复内存不足而开发的 Rust 守护进程。在启动代理前预留内存，无法容纳的进入队列，通过 cgroup v2 与 Linux 压力指标（PSI）控制被管理进程，不依赖提示词或代理自行释放内存。提供构建门控、按优先级的资源控制、内存驱逐前的 Git worktree 检查点与重启恢复，以及终端 TUI 监控。仅管理经 Vivarium 启动的代理，Docker 内存只统计不控制，完整 cgroup 强制执行需委托配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 cgroup v2 与 PSI 的内存预留与准入控制（队列排队）
- 内存驱逐前保存 Git worktree 检查点并可重启/恢复代理
- 限制并发构建、安装与测试的构建门控
- 终端 TUI 监控内存、CPU 与代理状态

## 适用场景

- 在 WSL2 上并行运行多个编码代理时减少 OOM 崩溃
- 按内存余量排队启动代理而非同时挤爆内存
- 限制后台代理负载、优先保障交互式代理

## 场景标签

 · 领域:开发者工具/agent 基础设施

## 证据(README 行号)

> L9: Vivarium is a Rust daemon for Linux and WSL2. It reserves memory before launching agents, queues work that cannot fi
> L13: - **Memory-aware scheduling:** start or queue agents based on available memory and existing reservations.
> L45: |Codex|Resource control and state hook|

## 星数曲线

```mermaid
xychart-beta
    title "Duioolllll/Vivarium 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-23"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-10 4 → 2026-12-23 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b1b6a99cd803` · [字段定义](../../DATASET.md)*
