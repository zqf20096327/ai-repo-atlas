# Megla123/Scream-P100

⭐ 153 · Cuda · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两块退役 Tesla P100 上运行大 MoE/稠密模型的推理引擎集**

针对两块 Tesla P100 16 GB 编写的六个 LLM 推理引擎合集，其中五个从零实现（q4e、ink2、mg、m5n、engine-hy4），一个移植自 Strata 的分层引擎；各引擎分别服务 Qwen4-35B-A3B、Inkling 2 Mini、Muse Glimmer 1.5、Mistral 5 Nano、Qwen3.8-Flash-Next 125B 与 Edge0-145B，通过 OpenAI 兼容 API 提供生成、图片输入与工具调用，支持最高 1M 上下文与四路并发。README 以基准表形式给出各引擎读写 tok/s 数据、逐条脚注说明测量条件与数值容差，并提供 build/setup/run 脚本。面向想在旧 Maxwell/Pascal 卡上本地跑大模型的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个推理引擎中五个从零编写，含自有 CUDA 内核与 GGUF 读取器
- OpenAI 兼容 API，支持图片与工具调用，q4e 支持四路并发且结果逐位一致
- 上下文最高 786,432 tokens（64 GB RAM），Muse Glimmer 1.5 达 1M
- 附带 tune/check.py、tune/tune.py、bench/bench.py 调优与基准工具

## 适用场景

- 用两块退役 P100 在本地跑 35B 级 MoE 模型
- 自建 OpenAI 兼容本地 API 服务多路对话
- 在旧 NVIDIA 卡上复现或测量引擎基准数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: - 🧠 **Big MoE and dense models on two retired Tesla P100 16 GB (2016), on engines built for them.**
> L37:  - an OpenAI-compatible API, pictures and tool calls;
> L119: |**`q4e`** (`engine-q4e/`)|**Not a Strata fork.** We wrote it from scratch for Qwen4-35B-A3B, for one conversation

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1 --> 166
    line [14, 17, 23, 25, 30, 31, 32, 36, 37, 39, 47, 67, 85, 97, 105, 109, 114, 116, 118, 124, 134, 138, 141, 143, 149, 153]
```

2026-11-24 14 → 2026-12-23 153（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1cd17c8a97f2` · [字段定义](../../DATASET.md)*
