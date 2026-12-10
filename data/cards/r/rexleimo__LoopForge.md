# rexleimo/LoopForge

⭐ 10 · Rust · 推送 2026-04-09 · [GitHub](https://github.com/rexleimo/LoopForge) · [官网](https://os.rexai.top/) · 个人维护

**为开发者的软件交付提供长时运行自主工作流的 Rust Agent 运行时**

以 CLI（loopforge）形态运行的个人 AI engineer：面向软件交付场景，支持长时间运行的工作流、持久化记忆、工具沙箱与模型路由，并带有 harness 检查点机制。内置 Planner/Builder/Reviewer/Release 四类 agent 的团队分工模式，各 agent 产出 plan.md、review.md 等文件。默认通过 OpenAI 兼容接口连接本地 Ollama，经 config.toml 将任务类型路由到不同 provider/model 组合；提供预编译二进制与 cargo 源码两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化记忆、工具沙箱与多 provider LLM 路由
- Planner/Builder/Reviewer/Release 四类 agent 的团队分工模式
- config.toml 按任务类型路由到 (provider, model) 组合
- 提供预编译二进制与 cargo 源码安装

## 适用场景

- 为软件交付任务搭建长时运行的 agent 工作流
- 本地 Ollama 环境下运行多 agent 协作开发
- 按任务类型在多个 LLM provider 间配置路由

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: LoopForge is a **personal AI engineer** for software delivery: long-running workflows, persistent memory, tool sandb
> L116: LoopForge supports multiple LLM providers via drivers:
> L124: `~/.loopforge/config.toml` defines providers and routes each task kind to a `(provider, model)` pair:

## 星数曲线

```mermaid
xychart-beta
    title "rexleimo/LoopForge 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c7d55066da5f` · [字段定义](../../DATASET.md)*
