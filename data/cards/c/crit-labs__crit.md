# crit-labs/crit

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**给开发者用 coding agent 构建并优化定制 LLM 推理引擎的工具包**

crit 提供一套供 coding agent 调用的推理引擎构建工具链：内置引擎运行时基础（请求调度、内存、采样、tokenizer、结构化输出等）、以插件形式组织的加速策略库、按用户 GPU 与模型现场编译调优的 kernel 模板，以及基于硬件物理上限的评测套件。工作流为 agent 逐个生成可服务的引擎候选并测量，所有步骤通过 CLI 记录；完成的引擎支持多模型路由（一次加载一个模型）。部署方式为向 coding agent 发提示词驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时 Core 提供 C ABI、请求调度、内存预算、采样与结构化输出等引擎基础件
- 加速策略以带测试的插件组织，含消融机制测量每个插件贡献
- kernel 以模板形式在用户机器上按模型 shapes 调优，对照 FP64 参考校验
- 一个引擎可挂多模型路由，路由按请求中的 model 名切换

## 适用场景

- 在指定 GPU 上为某个 Hugging Face 模型构建定制推理引擎
- 为已有推理引擎添加新模型或做性能优化
- 用物理上限评测了解引擎性能还有多少提升空间

## 场景标签

`推理引擎` `模型评测` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4: ### Agentic toolkit for building and optimizing high-performance inference engines tailored to your GPU and desired 
> L14: **Your coding agent builds the engine; `crit` gives it the runtime, the techniques, the kernels and the measurement

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 51 --> 61
    line [52, 53, 54, 55, 57, 56, 57, 58, 59, 60, 60]
```

2026-11-28 52 → 2026-12-27 60（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0d79f2beaf80` · [字段定义](../../DATASET.md)*
