# jaedync/crucible-strix-halo

⭐ 252 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 的本地 LLM 推理引擎，提供 OpenAI/Anthropic 兼容服务**

针对 AMD Ryzen AI Max+ 395（gfx1151）的 C++20/HIP 与 Rust 推理引擎：以 EXL3 与原生 MXFP4 插件加载模型，支持 Mistral 5 Nano、Qwen4、Qwen3.8 Flash Next、GLM-5.3、DeepSeek-V4.1 等多系列，经 OpenAI Chat/Responses 与 Anthropic Messages API 对外服务。机制上采用目标验证的投机解码（MTP/DSpark/DFlash2/DFly2）、带前缀共享与 SSD 溢出的分页 GPU KV 池，最多 16 流。需 Linux x86_64、ROCm 10.2、64–128 GB 统一内存；提供预编译安装脚本，也可从源码构建。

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

- 提供预编译安装脚本（SHA-256 校验）与源码构建两条路径
- 目标验证投机解码（MTP、DSpark、DFlash2、DFly2-LC）
- 分页 GPU KV 池：前缀共享、LIFO 暂停恢复、SSD 溢出
- OpenAI Chat/Responses 与 Anthropic Messages API，含视觉与最多 16 流

## 适用场景

- 在 AMD Strix Halo 设备上本地运行大语言模型
- 用 OpenAI/Anthropic 兼容 API 接入本地推理服务
- 长上下文（最高 1M ctx）与多流并发推理部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Crucible is a native C++/HIP and Rust inference engine for AMD Strix Halo (`gfx1151`).
> L18: ## Install and serve
> L72: - OpenAI Chat, Responses, and Anthropic Messages APIs with vision, `--lora`, and up to 16 streams.

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 266
    line [53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86, 90, 114, 138, 150, 162, 174, 182, 199, 208, 217, 223, 244, 247, 247]
```

2026-12-03 53 → 2027-01-02 247（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `445e542d847e` · [字段定义](../../DATASET.md)*
