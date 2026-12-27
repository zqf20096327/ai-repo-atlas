# jrvrc/open-neural-bus

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/jrvrc/open-neural-bus) · [官网](https://jrvrc.github.io/open-neural-bus/) · 个人维护

**冻结 Transformer 骨干上热插拔神经专家卡匣的开放 ABI**

ONB 定义 ONB-0.1 规范与运行时：在冻结的 Transformer Attention 骨干上通过 256 维标准总线挂载可移植的 .nmod 专家卡匣，含冻结主干与 fork、预解码 grounding/schema、可组合执行（Modulator×DecodeConstraint）、解码后 sanity 防火墙、SQLite 工具边界五层平面。提供 onb forge 一键编译、多轮 serve 会话与同族跨宽度迁移，以 PyPI 包发布，配套 Hugging Face 卡匣合集与 ZeroGPU 演示。面向在冻结 LLM 上构建可插拔专家能力的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONB-0.1 五平面架构 ABI（fork/grounding/执行/防火墙/工具边界）
- onb forge 一键编译 .nmod 卡匣，支持多轮 serve 会话
- 同族跨宽度迁移（0.5B → 1.5B），主干保持冻结
- 发布 6 个 Hugging Face 卡匣 bundle 及 ZeroGPU 实况演示

## 适用场景

- 在冻结 LLM 上挂载行为专家卡匣而不用重训权重
- 多卡匣并发挂载同一宿主模型做能力联邦
- 通过 SQLite 规则与安全覆盖做确定性输出管控

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: 1. **Frozen Trunk (`0 → L_fork`) + `onb.fork.v2`:** multimodal `inputs_embeds` and text share one universal `KV[0..
> L19: **A 256d plugin ABI (`ONB-Canon-v1`) plus an N-reader / 1-writer deterministic controller for frozen LLMs.** ONB ke
> L29: * **Not a Multi-LoRA Server (LoRAX, S-LoRA, vLLM):** Those scale request-level serving of standard, model-locked Lo

## 星数曲线

```mermaid
xychart-beta
    title "jrvrc/open-neural-bus 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 11 --> 25
    line [12, 18, 21, 24]
```

2026-12-24 12 → 2026-12-27 24（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d392dd1f00e0` · [字段定义](../../DATASET.md)*
