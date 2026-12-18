# synchopate/llama-modchip

⭐ 1,492 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 个人维护

**在纯 CPU/低内存机器上运行大型 MoE 模型的 llama.cpp 改造推理引擎**

基于 llama.cpp 改造的本地推理引擎（rebase 至 b12981），提供单一静态二进制，自动检测 CPU ISA（AVX-512/AVX2/ARM64 NEON/Apple Metal）、系统内存与模型家族，为 16–64 GB 内存档位选择对齐的量化检查点。核心机制包括 sparse-relu2 稀疏筛选、1-bit LM Head 短名单重打分、RouteCrack 2.0 推测解码与 HARP-Cache。README 明确声明部分优化路径有损（PPL 上升、Top-1 下降），性能数据为特定模型/模式下的实测值。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制自动检测 CPU ISA 与系统内存，按 16/24/32/64 GB 内存档位提供预设检查点
- 纯 CPU 运行 284B 总参/13.2B 激活的 MoE 模型（0 GPU 路径）
- README 逐项分解并声明 headline 数字的测量口径与有损范围
- 兼容标准 ggml 张量类型，部分模型可在未修改的上游 llama.cpp 上 drop-in 运行

## 适用场景

- 在无 GPU、仅 16–64 GB 内存的机器上本地运行大型 MoE 模型
- 在 Apple Silicon 与 x86 CPU 上做本地 LLM 推理基准对比
- 按内存档位选择合适的量化检查点做本地部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L37: One unified `llama-modchip v4.1.0` binary (`GLIBC <= 2.30`, static `libstdc++` & `libgomp`, zero external OpenMP `.
> L3: ### Unified 16 GB · 24 GB · 32 GB · 64 GB MaxQ Inference Engine for `Qwen4-35B-A3B`, `GLM-5.3-Flash`, `Qwen3.8-Flash

## 星数曲线

```mermaid
xychart-beta
    title "synchopate/llama-modchip 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1343 --> 1505
    line [1356, 1380, 1389, 1399, 1403, 1407, 1413, 1419, 1426, 1434, 1440, 1447, 1455, 1457, 1459, 1464, 1469, 1472, 1475, 1478, 1481, 1484, 1488, 1489, 1492]
```

2026-11-19 1,356 → 2026-12-18 1,492（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `848d52bf16f8` · [字段定义](../../DATASET.md)*
