# jaedync/crucible-strix-halo

⭐ 86 · C++ · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 的本地 EXL3 推理引擎，提供 OpenAI/Anthropic API**

运行在 AMD Ryzen AI Max+ 395（gfx1151）上的本地 LLM 推理引擎：Rust 二进制加载 C++20/HIP 编写的 EXL3 模型插件，支持精确投机解码（MTP/DFlash2）与内存/SSD 分层 KV 缓存，对外暴露 OpenAI Chat/Responses 与 Anthropic Messages API，含流式、工具、视觉、LoRA 与最多 16 路会话；附 Kiln 多模型仪表盘/网关。需 96–128 GB 统一内存、ROCm 10.2 与 Linux x86_64，README 自述为研究软件，仅面向单一 GPU 架构。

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

- 支持 OpenAI Chat/Responses 与 Anthropic Messages API（流式、工具、--vision、--lora）
- 精确投机解码（MTP/DFlash2），目标模型逐一验证草稿 token
- 内存/SSD 分层 KV 缓存，跨重启恢复多轮会话
- Kiln 多模型仪表盘与网关，服务监听 127.0.0.1 且支持密钥保护

## 适用场景

- 在 Strix Halo APU 上本地运行 EXL3 量化大模型并通过 API 访问
- 用本地推理服务替代云端 API 做多路并发对话
- 利用分层 KV 缓存快速恢复长上下文多轮会话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A native C++/HIP and Rust EXL3 inference engine for AMD Strix Halo (`gfx1151`).
> L4: It serves OpenAI and Anthropic APIs with exact speculative decoding and a tiered memory/SSD KV cache.
> L47: - **Hardware:** AMD Ryzen AI Max+ 395 (Radeon 8060S, `gfx1151`). Use 96 or 128 GB as shown above.

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 29 --> 91
    line [34, 35, 38, 41, 44, 47, 48, 49, 50, 51, 53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86]
```

2026-11-18 34 → 2026-12-17 86（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e2b542527aca` · [字段定义](../../DATASET.md)*
