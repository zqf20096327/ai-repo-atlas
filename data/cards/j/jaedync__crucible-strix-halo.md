# jaedync/crucible-strix-halo

⭐ 162 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 单一 GPU 架构的本地 LLM 推理引擎**

用 C++20/HIP 与 Rust 编写、针对 AMD Ryzen AI Max+ 395（gfx1151）的推理引擎，通过 OpenAI Chat/Responses 与 Anthropic Messages API 提供五个 MoE 模型家族的服务。机制上采用经目标模型校验的投机解码（MTP/DSpark）、统一动态 GPU KV 池（前缀共享、SSD 溢出、暂停恢复）及 EXL3/MXFP4 量化包。限制：仅支持该 GPU 架构，Linux x86_64，需 96–128 GB 内存，默认仅监听 127.0.0.1。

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

- 提供 OpenAI 与 Anthropic Messages 兼容 API，含视觉与 --lora
- 经目标模型校验的投机解码（MTP、DSpark、DFlash2）
- 统一动态 GPU KV 池：前缀共享、SSD 溢出、最多 16 流
- Kiln 多模型网关与仪表盘

## 适用场景

- 在 Strix Halo APU 上本地运行 MoE 大模型并向客户端提供 API
- 单卡多流并发推理服务
- 长上下文（1M）本地部署实验

## 场景标签

`推理引擎` `模型量化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A native C++/HIP and Rust inference engine for AMD Strix Halo (`gfx1151`), serving Mistral 5 Nano and four other MoE
> L76: - Rust `crucible` server loads C++20 ROCm/HIP EXL3 and native MXFP4 plugins (`libcrucible_*.so`) in-process.
> L79: - OpenAI Chat, OpenAI Responses (including Codex `namespace` tools), and Anthropic Messages APIs with vision, `--lo

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 26 --> 174
    line [38, 41, 44, 47, 48, 49, 50, 51, 53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86, 90, 114, 138, 150, 162]
```

2026-11-23 38 → 2026-12-22 162（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `83afa892f33a` · [字段定义](../../DATASET.md)*
