# notGOKU/uncensored-ai

⭐ 15 · 推送 2026-12-16 · [GitHub](https://github.com/notGOKU/uncensored-ai) · 个人维护

**面向开发者的无审查模型托管 API 服务**

Abitmodels 以托管 API 形式提供一组无对齐限制的模型，包括无审查 LLaMA、abliterated Mistral、GPT 风格模型与 GGUF 量化社区版本。README 简述 abliteration 机制：定位模型内部与拒绝请求相关的方向并从权重中投影移除，无需整体重训练。模型部署在 GPU 推理节点上，通过 API key 提供访问，带速率限制与用量计量。README 未给出本地安装方式，以托管服务形式交付。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管无审查/abliterated 模型（LLaMA、Mistral、GPT 风格）
- GGUF 量化社区构建版本
- GPU 推理节点托管，API key 访问
- 按 key 速率限制与用量计量

## 适用场景

- 通过 API 调用无对齐限制的开源模型
- 托管使用量化后的社区模型版本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Uncensored. Abliterated. Unrestricted.
> L22: Models are served from GPU-backed inference nodes with per-key rate limiting and usage metering.

## 星数曲线

```mermaid
xychart-beta
    title "notGOKU/uncensored-ai 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 7 --> 17
    line [8, 16, 15, 15]
```

2026-12-18 8 → 2026-12-24 15（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `83c259665c74` · [字段定义](../../DATASET.md)*
