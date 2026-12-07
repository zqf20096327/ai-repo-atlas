# gomlx/gomlx

⭐ 1,707 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/gomlx/gomlx) · 组织维护

**Go 语言机器学习与数学框架：训练/微调/运行模型**

GoMLX 提供 Go 语言的机器学习与通用数学库和工具，用于训练、微调、修改和组合模型，可读取 HuggingFace 上的模型。核心机制是定义统一的后端 API，由 6 种后端实现执行计算：纯 Go 后端（可编译到 WASM）、基于 OpenXLA 的 xla 后端（JIT 编译到 CPU/GPU/TPU）、基于 ONNX Runtime 的 onnx 后端，以及实验性纯 Go CUDA 后端、Apple mps/mlx 后端。通过 GOMLX_BACKEND 环境变量选择后端；支持 XLA Shardy 分布式执行和 PEFT/LoRA 微调。README 自述更偏啰嗦的 API 风格。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 backend API 下 6 种后端实现：xla、go、onnx、cuda、mps、mlx
- 纯 Go 后端无 C/C++ 依赖，可编译到 WASM 在浏览器运行
- 支持 PEFT/LoRA 微调，零代码改动注入低秩适配器
- 支持 XLA Shardy 多 TPU/多 GPU 分布式执行

## 适用场景

- 用 Go 构建和训练自己的机器学习模型
- 在 Go 服务中运行 HuggingFace 上的模型做推理
- 将模型导出为 .onnx 供其他推理系统使用
- 在浏览器中通过 WASM 运行模型推理

## 场景标签

`微调` `模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: **GoMLX** is an easy-to-use set of Machine Learning and generic math libraries and tools.
> L23: It can be used to train, fine-tune, modify, and combine machine learning models (it reads models from HuggingFace,
> L126: GoMLX is a friendly "intermediary ML API", that hosts a common API and a library

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/gomlx 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1659 --> 1711
    line [1663, 1668, 1669, 1672, 1674, 1676, 1678, 1680, 1682, 1683, 1686, 1687, 1690, 1691, 1692, 1695, 1697, 1696, 1698, 1700, 1704, 1705, 1707]
```

2026-11-07 1,663 → 2026-12-07 1,707（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `9c73700229f7` · [字段定义](../../DATASET.md)*
