# aiddevgen-dev/aidevgen-engine

⭐ 61 · C++ · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/aiddevgen-dev/aidevgen-engine) · [官网](https://aidevgen.org) · 组织维护

**基于 llama.cpp 的本地 LLM 推理引擎，面向消费级 CPU/GPU**

一个在 llama.cpp 基础上构建的本地推理引擎，针对 Qwen4-35B-A3B（35B 参数、约 3B 激活参数的混合专家模型）在消费级 CPU 与 GPU 上的运行做优化，同时兼容其他 GGUF 模型。每项优化封装为独立的 AIDEV_* 环境变量开关，默认关闭；涉及数学路径的改动在发布前与未加开关路径做对比验证。提供 Windows/Linux 预编译二进制与配套 GGUF 模型，README 给出 A/B 交替测量的基准数据并限定具体硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 llama.cpp，预编译 Windows/Linux 二进制与现成 GGUF 模型
- 每项优化为独立 AIDEV_* 环境变量开关，默认关闭
- 触及数学路径的改动发布前与未改动路径对比验证
- RAM 分层与专家预取支持内存不足以装载全部专家的机器

## 适用场景

- 在自己电脑的 CPU/GPU 上本地运行 Qwen4 系列模型
- 企业内网私有部署 LLM，数据不出本机网络
- 在内存受限的机器上运行 MoE 大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run Qwen4-35B-A3B locally.** Fast, verified local LLM inference on consumer CPUs and GPUs, with
> L10: **aidevgen engine** is built on llama.cpp, tuned to run
> L12: consumer CPUs and GPUs, and to work well with other GGUF models generally. Every optimization in

## 星数曲线

```mermaid
xychart-beta
    title "aiddevgen-dev/aidevgen-engine 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 32 --> 63
    line [34, 45, 52, 56, 58, 61, 61]
```

2026-12-23 34 → 2026-12-31 61（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `55a0527d9b34` · [字段定义](../../DATASET.md)*
