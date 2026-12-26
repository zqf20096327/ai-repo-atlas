# jaedync/crucible-strix-halo

⭐ 208 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 的本地 LLM 推理引擎**

针对 AMD Ryzen AI Max+ 395（gfx1151）单一 GPU 架构的原生 C++/HIP 与 Rust 推理引擎，内置 Rust 服务器加载 C++20 EXL3/MXFP4 插件，以 OpenAI Chat/Responses 与 Anthropic Messages API 对外提供五个 MoE 模型家族的服务。机制上使用经目标模型验证的精确投机解码（MTP/DSpark/DFlash2）与统一动态 GPU KV 池（前缀共享、暂停恢复、SSD 溢出）。限制：仅支持 Linux x86_64 与 ROCm 10.2，默认仅监听 127.0.0.1 且无 TLS，定位为研究软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI Chat/Responses 与 Anthropic Messages API，支持视觉、LoRA 与最多 16 路流
- 精确投机解码（MTP、DSpark、DFlash2），由目标模型验证
- 统一动态 GPU KV 池：前缀共享、LIFO 暂停恢复、SSD 溢出与 kv-pool API
- 预编译 release 安装（SHA-256 校验）与源码构建两种途径

## 适用场景

- 在 Strix Halo APU 上本地部署并服务多个 MoE 大模型
- 用兼容 OpenAI/Anthropic API 的本地端点接入客户端
- 测试多流并发下的解码吞吐与长上下文表现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A native C++/HIP and Rust inference engine for AMD Strix Halo (`gfx1151`), serving Mistral 5 Nano and four other MoE
> L76: - Rust `crucible` server loads C++20 ROCm/HIP EXL3 and native MXFP4 plugins (`libcrucible_*.so`) in-process.
> L79: - OpenAI Chat, OpenAI Responses (including Codex `namespace` tools), and Anthropic Messages APIs with vision, `--lo

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 31 --> 224
    line [47, 48, 49, 50, 51, 53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86, 90, 114, 138, 150, 162, 174, 182, 199, 208]
```

2026-11-27 47 → 2026-12-26 208（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8c7d239f5773` · [字段定义](../../DATASET.md)*
