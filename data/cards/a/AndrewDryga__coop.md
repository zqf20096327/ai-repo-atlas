# AndrewDryga/coop

⭐ 101 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/AndrewDryga/coop) · [官网](https://coop.dryga.com/) · 个人维护

**在受限沙箱中运行编码 agent 的 CLI 与 Mac 应用**

co:op 把 Claude Code、Codex、Antigravity、Grok 等 CLI 编码 agent 运行在容器沙箱中，隐藏 SSH 密钥、.env 等敏感文件并按白名单过滤网络出口；提供任务队列与循环编排（多模型互相评审、用量限额自动切换）、跨机器分布式 worker、Mac 桌面应用管理界面。需 Git 与容器运行时（Docker 或 Apple Container），以静态二进制、.dmg 安装包或源码构建方式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 容器沙箱隔离：隐藏敏感文件、eBPF 与挂载保护、网络白名单过滤
- 任务队列编排：多模型预设分工、互相评审、用量限额自动切换账号
- 分布式 agent：一个 controller 向多台主机 worker 派发任务
- Mac 应用提供任务板、截图对比评审、网络访问日志与账户用量面板

## 适用场景

- 让编码 agent 隔夜批量处理任务队列，早上统一评审合并
- 在敏感基础设施项目中使用编码 agent 而不暴露 SSH 密钥与 .env
- 在多台机器上池化运行 agent 任务
- 跨 Claude、Codex 等不同 provider 组合规划-评审-实现流水线

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: 1. The sandbox keeps your secret files, SSH keys and other repos out of the agent's reach.
> L21: 2. The orchestrator lets agents from different providers work through a task queue
> L78: If you want to run agents on several machines, co:op gives you the pieces to build your own

## 星数曲线

```mermaid
xychart-beta
    title "AndrewDryga/coop 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-22", "2026-12-30"]
    y-axis "stars" 99 --> 102
    line [101, 100, 101, 101]
```

2026-12-01 101 → 2026-12-30 101（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `817be623651a` · [字段定义](../../DATASET.md)*
