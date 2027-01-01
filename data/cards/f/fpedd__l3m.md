# fpedd/l3m

⭐ 16 · C · MIT · 推送 2026-11-28 · [GitHub](https://github.com/fpedd/l3m) · 个人维护

**把小型语言模型驻留 CPU 缓存的推理引擎**

l3m 是一个以 C11 编写的极简推理引擎，将小型语言模型的权重矩阵按核切分，使其完全驻留在各 CPU 核的 L2/L3 缓存中，每次生成都从缓存读取权重，避免 DRAM 带宽瓶颈。加载器会拒绝超出缓存预算的模型，可通过缩小 KV 缓存或强制加载绕过。提供 CLI 与 Python API 两种用法，包含导出器、基准与困惑度测试脚本。仅支持 Linux 与带 AVX2 的 x86-64 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权重按核切分驻留 CPU 缓存，从缓存流式读取权重
- 提供 CLI 与 Python API 两种推理方式
- 附硬件预算查看、fp32 参考对比、与 llama.cpp 基准脚本
- 内置 HuggingFace 权重导出器（stories15M、SmolLM2-135M 等）

## 适用场景

- 在桌面 CPU 上为可放入缓存的小模型做高速文本生成
- 量化后小模型的推理速度与困惑度对比实验
- 缓存驻留推理机制的学习与复现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: l3m is a minimal inference engine that keeps small language models entirely in CPU cache. Each
> L13: weight matrix across the cores until each shard fits in its core's cache, then streams the
> L23: ./l3m generate stories15M.l3m -p "Once upon a time" -n 200

## 星数曲线

```mermaid
xychart-beta
    title "fpedd/l3m 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-25", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-03 15 → 2027-01-01 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5604950b5e58` · [字段定义](../../DATASET.md)*
