# RayTrace-Inc/RayTrace

⭐ 168 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/RayTrace-Inc/RayTrace) · [官网](https://www.raytracer.si/) · 组织维护

**本地沙箱隔离运行 coding agent 并审计其实际行为**

RayTrace 提供本地沙箱环境，在隔离副本中运行 Claude Code、Codex 等 coding agent，并通过沙箱外独立采集器记录进程退出码、文件变更与网络连接，与 agent 汇报的 tool calls 在 dashboard 中对照核验。沙箱基于 gVisor 与 Lima Linux VM，Git 项目以副本形式进入沙箱保持原 checkout 不变。需 Node.js 或 PyPI 包（自带 Node.js 运行时），支持 macOS/Linux 与 WSL2，另提供云端托管选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱内运行 agent，沙箱外独立采集进程、文件与网络记录
- tool calls 与系统级证据在 dashboard 中对照
- Playground 可 fork 已记录的运行并修改指令对比结果
- 支持 Claude Code/Codex/Gemini CLI/OpenCode/Hermes Agent 启动

## 适用场景

- 核验 agent 声称的测试结果是否与实际进程一致
- 在项目副本中试运行 agent，避免改动原 checkout
- 对比不同指令下 agent 任务的执行差异

## 场景标签

`LLM 可观测性` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L5:  Run coding agents in a sandbox. Check their answers against what actually ran.
> L64: A local sandbox runs under gVisor inside a Lima Linux VM. RayTrace brings two records together in the dashboard. Th
> L74: ## Supported agents

## 星数曲线

```mermaid
xychart-beta
    title "RayTrace-Inc/RayTrace 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 143 --> 170
    line [145, 149, 148, 151, 157, 160, 161, 163, 165, 166, 165, 166, 167, 168, 168]
```

2026-12-04 145 → 2027-01-01 168（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7becd8bb4bba` · [字段定义](../../DATASET.md)*
