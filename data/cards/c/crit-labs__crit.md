# crit-labs/crit

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**面向开发者的推理引擎构建工具包：让 agent 为你的 GPU 与模型定制高性能推理引擎**

crit 是一个 agentic toolkit：用户给编码 agent 一段 prompt，agent 基于 crit 提供的 Core SDK、插件化推理策略、GPU kernel 模板与质量评估套件（crit-eval），从 Hugging Face checkpoint 构建专属推理引擎。用户预先设定质量预算（speed/preserve 与 relaxed/strict），引擎按 perplexity ratio、mean KL、p99 KL 指标认证后交付；多个引擎经 crit serve 以路由方式在同一地址下运行。README 未给出独立安装命令，使用方式为向 coding agent 提供仓库引用。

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

- 插件化推理策略（attention、KV cache、drafter 等槽位）与消融评估机制
- 自带 GPU kernel 模板，在本机按模型形状调优并对照 FP64 参考校验
- 质量预算机制：speed/preserve 与 relaxed/strict 两维可配置并冻结记录
- 多模型多路由统一运行时：crit serve 在同一地址后加载请求指定的模型

## 适用场景

- 为自己的模型和 GPU 构建一个可长期维护的专属推理引擎
- 让 coding agent 在设定的质量预算内自动调优推理性能
- 把多个自建引擎统一到单一服务地址下按路由加载
- 按硬件物理极限评估引擎还有多少优化空间

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: **`crit` is an agentic toolkit for building an inference engine for your model, on your GPU.**
> L44: **Curated high-impact inference strategies 📊**
> L55: > Every bespoke engine you build would normally be one more server to run. In `crit` each model is a route with its

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-24", "2027-01-02"]
    y-axis "stars" 53 --> 61
    line [54, 55, 57, 56, 57, 58, 59, 60, 60]
```

2026-12-03 54 → 2027-01-02 60（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ec8e035f106a` · [字段定义](../../DATASET.md)*
