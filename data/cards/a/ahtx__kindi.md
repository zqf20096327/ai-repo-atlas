# ahtx/kindi

⭐ 254 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**在低价 GPU、Arm 板卡和 CPU 上运行本地 LLM 的推理引擎**

Kindi 是一个面向低价硬件的语言模型推理引擎，覆盖从 1 GB 显存的 Quadro K420 到 RTX 50 系列、CMP 170HX、AMD Radeon 780M/840M/8060S 以及 x86-64 与 Apple CPU。内置 OpenAI 兼容服务器，提供 prompt 缓存、tool calls、thinking 模式、投机解码（MTP head）与多请求并发；`kindi use` 下载并选择模型，`kindi verify` 对照参考运行时校验。README 以大量同卡同模型同上下文的测量表格给出与 llama.cpp、ik_llama.cpp 的逐项数据。安装方式为 Linux/Windows 官方脚本（Windows 走 WSL2）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器，含 prompt 缓存、tool calls、thinking 模式与投机解码
- 支持 NVIDIA Kepler 至 RTX 50、AMD Radeon 780M/840M/8060S、x86-64 与 Apple CPU
- `kindi use` 下载选型、`kindi verify` 对照 Prism runtime 校验模型文件
- README 提供 262 组同卡对比测量的设置与数据（docs/BENCHMARKS.md）

## 适用场景

- 在只有 1-8 GB 显存的旧卡或核显上运行 MoE 与量化模型
- 在无显卡的 x86-64 CPU 或 Apple silicon 上跑 Bonsai/A3B 模型
- 需要 OpenAI 兼容本地服务端并使用 tool calls 与结构化输出

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Kindi is a custom inference engine for language models on low-cost GPUs. It runs Prism ML's ternary
> L16: supports AMD Radeon 780M, 840M and 8060S graphics, and x86-64 CPUs. The OpenAI-compatible server has a prompt

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 185 --> 260
    line [191, 196, 197, 199, 203, 208, 210, 212, 211, 213, 216, 218, 228, 230, 232, 235, 241, 243, 247, 248, 251, 252, 253, 254]
```

2026-11-19 191 → 2026-12-18 254（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c76e8f52f987` · [字段定义](../../DATASET.md)*
