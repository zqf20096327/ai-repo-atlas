# EvoMap/evolver

⭐ 8,727 · JavaScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/EvoMap/evolver) · [官网](https://evomap.ai) · 组织维护 · 中文 README

**给 AI agent 提供可审计自进化能力的引擎**

基于 GEP 协议的 agent 自进化引擎：每个周期扫描项目 memory/ 目录的运行日志与信号，从内置 Gene/Capsule 资产池选出匹配条目，生成协议约束的 GEP prompt 输出到 stdout，并写入 EvolutionEvent 供审计。本体是 prompt 生成器，不修改源码、不执行命令；通过 setup-hooks 接入 Cursor、Claude Code、Codex、Kiro、opencode、OpenClaw 等运行时。经 npm 全局安装，需 Node.js ≥22.12 与 git 仓库环境，核心功能完全离线运行；连接 EvoMap 网络为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 扫描 memory/ 日志并从本地 GEP 资产池生成协议约束的 prompt
- 每次运行写入 EvolutionEvent，提供审计轨迹
- setup-hooks 一条命令接入 6 个 agent 运行时（Cursor/Claude Code/Codex/Kiro/opencode/OpenClaw）
- 核心功能离线运行，git 用于回滚与影响范围计算

## 适用场景

- 把零散的 prompt 调整沉淀为可审计、可复用的进化资产
- 在 git 项目中周期性运行进化循环，累积经验到 Gene
- 给现有 agent 运行时挂接自动进化 hook

## 场景标签

`Agent 框架` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L45: - **What it is**: A GEP-powered self-evolution engine for AI agents.
> L111: 4. It prints a **GEP prompt** to stdout -- that's the artifact. Copy it into your agent, or let a host runtime (Op
> L130: ### 4. Wire up your agent runtime (optional)

## 星数曲线

```mermaid
xychart-beta
    title "EvoMap/evolver 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8713 --> 8773
    line [8751, 8752, 8753, 8750, 8751, 8753, 8755, 8757, 8759, 8760, 8762, 8764, 8765, 8766, 8768, 8718, 8721, 8726, 8728, 8724, 8727, 8729, 8730, 8726, 8727, 8727]
```

2026-11-27 8,751 → 2026-12-26 8,727（-24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4a004343849d` · [字段定义](../../DATASET.md)*
