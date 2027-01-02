# NVIDIA/hyperflare-inference

⭐ 1,161 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/NVIDIA/hyperflare-inference) · 组织维护

**面向 NVIDIA SM103/SM120/SM121 GPU 的本地推理服务器**

NVIDIA 出品的本地推理服务器，面向长对话、coding agent 与反复工具调用场景。模型以签名的 core 分发，core 内含权重、编译后的 GPU 代码、CUDA graphs 与内存布局；在具备兼容 GPU 与 NVIDIA 驱动的机器上，`flare run <core>` 无需 Python 或 CUDA toolkit 即可启动服务。架构上由 Helios 推理引擎承担加载、内存映射、调度与 I/O，提供前缀缓存与前缀 offload、`flare plan` 预览 KV cache 分配，并承诺 core 格式的向后兼容。core 构建需用 Ignition 工具链在 Linux 完成。Apache 2.0 许可。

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

- 签名 core 分发格式，含权重、编译 GPU 代码与 CUDA graphs
- 运行时无需 Python 或 CUDA toolkit
- 前缀缓存与 host RAM/磁盘前缀 offload 支持长对话
- core 格式向后兼容，升级服务器无需重建 core

## 适用场景

- 在本地 NVIDIA GPU 上为 coding agent 提供推理服务
- 长对话场景下的 KV cache 复用与 offload
- 集群环境（经 Orbit 管理）部署模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: NVIDIA Hyperflare is a local inference server for NVIDIA SM103/SM120/SM121 GPUs,
> L10: On a machine with compatible GPUs and an NVIDIA driver, `flare run <core>`
> L20: In this analogy, the model core is the application and the inference engine

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/hyperflare-inference 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 909 --> 1175
    line [931, 940, 947, 953, 959, 963, 973, 978, 981, 986, 987, 994, 1012, 1024, 1034, 1036, 1039, 1050, 1069, 1089, 1096, 1101, 1104, 1108, 1133, 1153, 1153]
```

2026-12-03 931 → 2027-01-02 1,153（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `737d09a86405` · [字段定义](../../DATASET.md)*
