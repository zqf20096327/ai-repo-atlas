# samuelfaj/distill

⭐ 785 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/samuelfaj/distill) · [官网](https://www.samuelfaj.com/en/distill/) · 个人维护

**面向开发者的省 token 编码 agent 终端工具**

轻量级编码 agent harness 与 TUI，通过主模型/工作者模型/工具模型三层配置，把任务委派给更便宜的模型以减少 token 消耗；内置 Caveman（压缩行文）与 Ponytail（最小实现）两条不可关闭的规则集，提供 UltraSave/UltraFast/UltraCode/Auto/Normal 五种执行模式并附成本与耗时基准。支持 Grok、Claude、Codex 订阅及 OpenAI 兼容协议模型，通过 OpenRouter 登录，经 shell 安装脚本部署于 macOS/Linux/Windows。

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

- 主模型/工作者模型/工具模型三层模型配置与 /tiers 编辑
- 五种执行模式并附成本、耗时对比基准
- 内置 Caveman 与 Ponytail 两条不可关闭的系统提示规则集
- 支持 OpenAI 兼容协议的任意模型

## 适用场景

- 用订阅账号跑编码任务并降低 token 花费
- 为主模型搭配更便宜的 worker 模型分摊工作
- 对 agent 执行成本与耗时做基准对比

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Distill is a lightweight coding agent harness and TUI, built to **get far more done
> L8: It works with Grok, Claude and Codex subscriptions, and with any model that speaks the
> L85: |Tier|Purpose|Picker|

## 星数曲线

```mermaid
xychart-beta
    title "samuelfaj/distill 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 761 --> 787
    line [773, 763, 777, 781, 780, 781, 780, 781, 782, 785, 782, 784, 783, 784, 785]
```

2026-11-02 773 → 2026-12-05 785（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `561defc55ff2` · [字段定义](../../DATASET.md)*
