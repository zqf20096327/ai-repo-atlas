# jaedync/crucible-strix-halo

⭐ 182 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 的本地 LLM 推理引擎与 API 服务**

针对 AMD Ryzen AI Max+ 395（gfx1151）单一 GPU 架构的 C++/HIP 与 Rust 推理引擎，以本地方式运行五类 MoE 模型（Mistral 5 Nano、Qwen4、Flash-Next、GLM 5.3、DeepSeek-V4.1），对外提供 OpenAI Chat/Responses 与 Anthropic Messages API。机制上采用 EXL3/MXFP4 量化插件、经目标模型校验的精确投机解码、统一动态 GPU KV 池（前缀共享、暂停恢复、SSD 溢出），并附带多模型网关 Kiln。需要 64–128 GB 统一内存、Linux x86_64 与 ROCm 10.2。自述为研究软件，默认监听 127.0.0.1 无 TLS。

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

- 以 C++20 ROCm/HIP 插件加载 EXL3 与原生 MXFP4 量化模型
- 提供 OpenAI Chat/Responses 与 Anthropic Messages API，支持 vision、LoRA 与 16 路并发流
- 统一动态 GPU KV 池：前缀共享、LIFO 暂停/恢复、SSD 溢出与管理端点
- 附 Kiln 多模型网关与仪表盘；提供 prime 与 abliterated 两种可选运行模式

## 适用场景

- 在 Strix Halo APU 上以本地引擎服务多个 MoE 大模型
- 给本地客户端提供 OpenAI/Anthropic 兼容的推理端点
- 长上下文（最高 1M）与多路并发流场景下的本地推理服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A native C++/HIP and Rust inference engine for AMD Strix Halo (`gfx1151`), serving Mistral 5 Nano and four other MoE
> L79: - OpenAI Chat, OpenAI Responses (including Codex `namespace` tools), and Anthropic Messages APIs with vision, `--lo
> L94: This is research software for one GPU architecture.

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 27 --> 196
    line [41, 44, 47, 48, 49, 50, 51, 53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86, 90, 114, 138, 150, 162, 174, 182]
```

2026-11-25 41 → 2026-12-24 182（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dc16f7041268` · [字段定义](../../DATASET.md)*
