# jaedync/crucible-strix-halo

⭐ 244 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 的本地 LLM 推理引擎与 API 服务**

针对 AMD Ryzen AI Max+ 395 (gfx1151) 单一架构的原生 C++/HIP 与 Rust 推理引擎，以预构建发布或源码方式安装，通过 `./crucible serve` 下载并运行 Mistral、Qwen、GLM、DeepSeek 等模型，对外提供 OpenAI Chat/Responses 与 Anthropic Messages API。关键机制包括由目标模型校验的精确投机解码（MTP/DSpark/DFlash2）、带前缀共享与 SSD 溢出的统一动态 GPU KV 池、多模型网关 Kiln。限制：仅支持 Linux x86_64 与 ROCm 10.2，需 64–128 GB 内存，默认仅监听 127.0.0.1 且无 TLS。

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

- 支持 OpenAI Chat/Responses 与 Anthropic Messages API（含 vision、LoRA、最多 16 流）
- 精确投机解码（MTP/DSpark/DFlash2），由目标模型校验
- 统一动态 GPU KV 池：前缀共享、LIFO 暂停恢复、SSD 溢出、管理端点
- Kiln 多模型网关与仪表盘

## 适用场景

- 在 AMD Strix Halo 机器上本地运行大模型并经 OpenAI 兼容 API 调用
- 为多客户端提供多模型网关服务
- 长上下文（最高 1M）与多流并发解码场景

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Crucible is a native C++/HIP and Rust inference engine for AMD Strix Halo (`gfx1151`). Version `v0.61.0` stops tool 
> L76: - Rust `crucible` server loads C++20 ROCm/HIP EXL3 and native MXFP4 plugins (`libcrucible_*.so`) in-process.
> L79: - OpenAI Chat, OpenAI Responses (including Codex `namespace` tools), and Anthropic Messages APIs with vision, `--lo

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 31 --> 263
    line [50, 51, 53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86, 90, 114, 138, 150, 162, 174, 182, 199, 208, 217, 223, 244]
```

2026-12-01 50 → 2026-12-31 244（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5f9a2b385a25` · [字段定义](../../DATASET.md)*
