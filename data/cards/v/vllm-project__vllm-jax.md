# vllm-project/vllm-jax

⭐ 10 · 推送 2026-10-19 · [GitHub](https://github.com/vllm-project/vllm-jax) · [官网](https://docs.vllm.ai/projects/tpu) · 组织维护

**vLLM 的 TPU 硬件插件：在 TPU 上运行 JAX 模型服务**

vLLM JAX（原 tpu-inference）是 vLLM 的硬件插件，用于在 TPU 上提供 JAX 模型的推理服务，目标包括提升 TPU 硬件性能并保持 vLLM 标准用户体验、遥测与接口。PyTorch 模型在 TPU 上的服务由独立项目 vllm-torchtpu 承担。当前代码、issue 与 PR 仍位于 tpu-inference 仓库，本项目为迁移后的新家。推荐 TPU 代次为 v7x、v5e、v6e，v3/v4/v5p 为实验性支持，并提供 v7x/v6e 的 recipes。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- vLLM 硬件插件，在 TPU 上服务 JAX 模型
- 保持 vLLM 标准用户体验、遥测与接口
- 推荐 v7x/v5e/v6e，实验性支持 v3/v4/v5p
- 提供 v7x（Ironwood）与 v6e（Trillium）recipes

## 适用场景

- 在 TPU 上部署和运行 JAX 模型的推理服务
- 沿用 vLLM 接口与遥测体验服务 TPU 上的模型
- 为不同 TPU 代次查找经过验证的模型与功能矩阵

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: vLLM JAX (`vllm-jax`, formerly `tpu-inference`) is the vLLM hardware plugin for serving JAX models on TPU. It aims 
> L17: - Keep vLLM's standard user experience, telemetry, and interface.

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-jax 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-27 10 → 2026-12-28 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `569a3d735aac` · [字段定义](../../DATASET.md)*
