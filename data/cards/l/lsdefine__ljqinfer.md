# lsdefine/ljqinfer

⭐ 11 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lsdefine/ljqinfer) · 个人维护 · 中文 README

**在昇腾910B/A100等硬件上部署DeepSeek等模型的推理引擎**

面向 DeepSeek、GLM、Qwen 系列模型的专用推理引擎仓库：为 NVIDIA A100/A800、昇腾 910B3、MetaX C588 等硬件提供可直接部署的成熟实现（含 W4A8/W8A8 量化、MTP/DSpark/DFlash2 投机解码、前缀缓存、KV 状态恢复），并按模型×硬件组合给出性能数据与部署指南。其 agent 驱动工作流（GA/GenericAgent）可基于开发历史对新硬件、模型或负载做内核、内存管理与执行的适配迭代。README 未含统一安装命令，各实现通过对应部署指南构建启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个模型 × 8 个专用实现，覆盖 A100/A800、910B3 与 MetaX C588
- DeepSeek-V4.1-Flash 提供 W4A8 量化与 DSpark Q6 投机解码，支持单机或 P/D 分离集群
- OpenAI / Anthropic 兼容 API，支持流式与非流式输出及 512K API 上下文
- agent 驱动适配流程：基于实现的开发历史持续优化内核、缓存与调度

## 适用场景

- 在昇腾 910B3 上部署 DeepSeek-V4.1-Flash 推理服务
- 将现有模型实现适配到新硬件或新负载
- 需要 P/D 分离架构的大上下文推理服务部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: An agent-driven inference engine project for DeepSeek, GLM, and Qwen on NVIDIA A100/A800, Ascend 910B3, and MetaX C5
> L9: The repository provides mature, directly deployable implementations, including **DeepSeek-V4.1-Flash on NVIDIA A100 
> L128: - **NVIDIA A100 / SM80:** Deployment guide — 8×A100 NVLink, EP8/TP8, FP8 / FP4 weights, and DSpark speculative dec

## 星数曲线

```mermaid
xychart-beta
    title "lsdefine/ljqinfer 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 3 --> 12
    line [4, 10, 11, 11]
```

2026-10-31 4 → 2027-01-01 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `83f133cf14ae` · [字段定义](../../DATASET.md)*
