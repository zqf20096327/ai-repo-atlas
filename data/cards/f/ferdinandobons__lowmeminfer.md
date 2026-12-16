# ferdinandobons/lowmeminfer

⭐ 20 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ferdinandobons/lowmeminfer) · [官网](https://ferdinandobons.github.io/lowmeminfer/) · 个人维护

**在低内存 Apple Silicon Mac 上以 SSD 流式读取运行大模型**

面向内存有限的 Apple Silicon Mac 的本地推理引擎：不进一步量化权重，将 Qwen4-35B GSQ 文件中的 MoE 专家按需从 SSD 流式读取，高频专家驻留 RAM 缓存，GPU 工作期间预取后续读取，并用自定义 Metal 内核直接在已发布的量化权重上计算。提供终端聊天 CLI、`--offline` 离线模式、本地 API 服务器与实验性 macOS 启动器。在 8 GB MacBook Air M2 上实测解码 5.3 tokens/s，需 Apple Silicon（M1+）、Python 3.12+ 与模型下载后约 40 GB 磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 SSD 流式读取 MoE 专家，在 8 GB Mac 上运行 36.81 GB 的 Qwen4-35B 权重
- 不重量化、不跳过专家，MMLU 1,000 题结果与全量读取一致到比特级
- 自动按当前可用内存调整专家缓存与上下文长度，检查可离线运行
- 支持联网搜索工具的聊天模式与 `--offline` 纯本地模式，可接入编码 agent

## 适用场景

- 在 8 GB Apple Silicon Mac 上离线运行完整的 35B 级模型
- 后台运行编码 agent 等不要求即时响应的任务
- 本地处理必须不离开 Mac 的私密文档

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Run large language models on Macs with limited RAM.
> L112: LowMemInfer combines three techniques to run the published Qwen4 weights on an 8 GB Mac.
> L116: - **Compute directly on the published expert weights.** Metal kernels handle the mixed quantization formats withou


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7abf1c3ceeef` · [字段定义](../../DATASET.md)*
