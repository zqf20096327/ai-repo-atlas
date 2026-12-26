# samuelfaj/distill

⭐ 793 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/samuelfaj/distill) · [官网](https://www.samuelfaj.com/en/distill/) · 个人维护

**面向订阅用户的省 token 编码 agent 终端工具**

Distill 是一个轻量级编码 agent harness 与 TUI，目标是以更少 token 完成更多工作。它支持 Grok、Claude、Codex 订阅账号以及任何 OpenAI 兼容协议的模型，通过 main/worker/utility 三层模型分级（主模型规划委派、worker 执行、utility 处理摘要压缩）和五种执行模式（UltraSave/UltraFast/UltraCode/Auto/Normal）控制成本与耗时。内置 Caveman 精简文风与 Ponytail 复用优先两条不可关闭的规则集，提供 BENCHMARKS.md 复现方法。可通过安装脚本装于 Mac/Linux/Windows，并可作为 ACP 命令接入 T3 Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层模型分级：main/worker/utility 各自可配模型与 effort 等级
- 五种执行模式（UltraSave/UltraFast/UltraCode/Auto/Normal）影响成本与耗时
- 内置 Caveman 与 Ponytail 两条不可关闭的系统提示规则集
- 支持 OpenRouter 登录与订阅账号接入，兼容 OpenAI 协议模型

## 适用场景

- 用订阅账号跑编码 agent 时降低 token 消耗与费用
- 以强模型为主模型、廉价模型为 worker 分层执行编码任务
- 把 Distill 作为 ACP provider 接入 T3 Code 使用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Distill is a lightweight coding agent harness and TUI, built to **get far more done
> L8: It works with Grok, Claude and Codex subscriptions, and with any model that speaks the
> L87: |Main model|Required. Owns every session: it plans, specifies, delegates, and reviews the work.|`/model` or `/tiers

## 星数曲线

```mermaid
xychart-beta
    title "samuelfaj/distill 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 781 --> 795
    line [782, 785, 782, 784, 783, 784, 785, 786, 788, 789, 790, 791, 789, 790, 791, 792, 793, 794, 793, 793]
```

2026-11-27 782 → 2026-12-26 793（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `78d8b5c1d374` · [字段定义](../../DATASET.md)*
