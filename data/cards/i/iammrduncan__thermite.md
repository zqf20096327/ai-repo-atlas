# iammrduncan/thermite

⭐ 128 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/iammrduncan/thermite) · [官网](https://usethermite.com) · 个人维护

**在自有硬件上运行自主 agent 研究与优化的开源 harness**

Thermite 是一个自主研究 harness，由中心 Control 平台（账本、调度器、agent 运行时、judge）与轻量硬件 runner 组成，经 NATS JetStream 通信；agent 提交改动，agent 无法触碰的评测代码负责测量、判定与晋升。提供 hill_climb/goal/research 三种 campaign 模式，统一 REST API、MCP、CLI 与 Web UI 表面，采用 Apache-2.0 Open-Core 模式（Pro/Enterprise 为商业插件）。要求 Node.js 22.19+，Linux 一键安装，runner 支持 Linux 与 macOS Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 campaign 模式：hill climb、goal、research，judge 在 agent 工作区外只读运行
- 单一 CORE_ACTIONS 注册表驱动 REST/MCP/CLI/Web UI，支持 PolicyGrant 权限过滤
- runner 硬件探测支持 CPU、CUDA（CDI 透传）、macOS Metal/MLX
- 捆绑 thermy 研究副驾与 web/notebooks/nats/git-sync 插件

## 适用场景

- 在自有机器上让 agent 长时间做代码优化并按统计置信度晋升改动
- 让 agent 基于可归档来源回答技术问题并生成结构化综述
- 通过 MCP/CLI 让外部 agent 委托管理 campaign 运行

## 场景标签

`模型评测` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Agents propose changes; code they cannot touch measures, judges, and promotes them.**
> L5: Thermite is an open-source **autoresearch harness** for long-running engineering, optimization, and evidence-backed 
> L119: |`packages/harness-libfx`|Built-in `HarnessPlugin` wrapping `libfx@0.0.18`: fenced PostgreSQL checkpoints, isolate

## 星数曲线

```mermaid
xychart-beta
    title "iammrduncan/thermite 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 112 --> 129
    line [113, 114, 119, 120, 121, 122, 123, 128]
```

2026-12-01 113 → 2026-12-30 128（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `37731e18a882` · [字段定义](../../DATASET.md)*
