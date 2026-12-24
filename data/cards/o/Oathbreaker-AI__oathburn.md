# Oathbreaker-AI/oathburn

⭐ 554 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Oathbreaker-AI/oathburn) · [官网](https://oathbreaker.ai) · 组织维护

**给本地 LLM 做自动去拒答/abliteration 的无训练修改工具**

Oathburn 是 Heretic 的维护分支，通过 ARA 或经典 abliteration 修改模型参数来抑制拒答与审查行为，无需训练；还提供减少 slop、谄媚、缩短回答等可配置目标，以及自写 scorer 插件机制。内部用 Optuna 的 TPE 优化器搜索修改参数，默认 100 次试验。支持多数稠密、多模态、MoE 与混合架构模型，可量化以降低显存需求，支持可复现模型（约 9 KB manifest）。维护方另通过 OpenAI 兼容 API 提供托管 abliterated 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需训练的自动拒绝移除：ARA 与方向消融（abliteration）两种修改器
- 基于 Optuna TPE 优化器自动搜索最小改动方案，可多 scorer 协同优化
- 可复现模型：9 KB manifest 即可在匹配环境下逐字节重建
- Heretic 配置、插件与环境变量的无缝迁移兼容

## 适用场景

- 在自己的 GPU 上把开源模型处理成不拒答的版本
- 批量调整模型回答风格（更简短、少谄媚、少套话）
- 无本地 GPU 时按 token 调用托管的 abliterated 模型
- 为 coding agent 添加第二个 abliterated 模型作为对照意见

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: **Oathburn removes refusals and censorship from LLMs automatically**, and can steer
> L18: Oathburn is a maintained fork of Heretic,
> L223: `modifier.py`) with a TPE-based optimizer powered

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathburn 星数(近 22 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 39 --> 600
    line [85, 120, 161, 183, 205, 213, 302, 356, 394, 416, 449, 469, 482, 499, 512, 523, 527, 530, 537, 542, 550, 554]
```

2026-11-30 85 → 2026-12-24 554（+469）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a29d2538753a` · [字段定义](../../DATASET.md)*
