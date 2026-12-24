# crit-labs/crit

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**给开发者的 agentic 工具包：配合编码代理构建与优化定制 LLM 推理引擎**

crit 为编码代理（coding agent）提供构建推理引擎所需的运行时基础、推理策略插件、可在用户 GPU 上就地调优的内核模板，以及基于硬件物理极限的评测工具 crit-eval。工作流为：代理读取模型规格与硬件配置，逐个组装候选引擎（attention、KV cache、drafter 等插槽由插件填充），经 smoke check、消融与 Eval 测量后迭代。限制方面：引擎构建依赖代理自行完成，crit 不提供预编译产物，内核需在本地构建与调优。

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

- 以插件插槽（attention、KV cache、drafter 等）组织推理策略，含消融开关测量每项贡献
- GPU 内核以模板形式分发，crit kernels sweep 在用户机器上按模型形状调优并对照 FP64 参考
- crit-eval 测量硬件带宽与矩阵乘速率，给出引擎性能对照物理极限的评估
- 内置成品模型插件（llama-qwen3-model、deepseek-v3-model 等）并支持代理为新架构自建

## 适用场景

- 让编码代理针对我的 GPU 和指定模型构建一个优化推理引擎
- 在我的现有推理引擎上按瓶颈应用已验证的加速策略
- 用统一基准对比自建引擎与既有引擎的速度和质量

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L4: ### Agentic toolkit for building and optimizing high-performance inference engines tailored to your GPU and desired 
> L25: Give one of these prompts to your coding agent and specify your target LLM or target engine:
> L80: **Inference is the engine itself: a core every engine runs on, and a curated collection of high-performance

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-24"]
    y-axis "stars" 49 --> 61
    line [50, 51, 52, 53, 54, 55, 57, 56, 57, 58, 59, 60]
```

2026-11-25 50 → 2026-12-24 60（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f8b5ad2cee6c` · [字段定义](../../DATASET.md)*
