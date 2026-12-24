# jaedync/crucible-strix-halo

⭐ 182 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 单一 GPU 的本地 LLM 推理引擎与 API 服务**

为 AMD Ryzen AI Max+ 395（gfx1151）编写的 C++/HIP 与 Rust 推理引擎：Rust 服务端在进程内加载 C++20 ROCm/HIP 的 EXL3 与 MXFP4 插件，本地服务五个 MoE 模型家族，对外提供 OpenAI Chat/Responses 与 Anthropic Messages API，含视觉输入、最多 16 路流。关键机制包括经目标模型校验的精确投机解码（MTP/DSpark/DFlash2）与统一动态 GPU KV 池（前缀共享、暂停恢复、SSD 溢出）。限 Linux x86_64 与 ROCm 10.2，自述为面向单一 GPU 架构的研究软件，默认仅监听 127.0.0.1。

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

- 进程内加载 ROCm/HIP EXL3 与 MXFP4 插件的 Rust 服务端
- 精确投机解码（MTP/DSpark/DFlash2），由目标模型校验
- 统一动态 GPU KV 池：前缀共享、LIFO 暂停恢复、SSD 溢出
- OpenAI 与 Anthropic Messages API，视觉输入与最多 16 路流

## 适用场景

- 在 AMD Ryzen AI Max+ 395 机器上本地运行并服务大模型
- 用 OpenAI/Anthropic 兼容 API 接入本地推理服务
- 需要长上下文（最高 1M）与多流并发解码的本地部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A native C++/HIP and Rust inference engine for AMD Strix Halo (`gfx1151`), serving Mistral 5 Nano and four other MoE
> L79: - OpenAI Chat, OpenAI Responses (including Codex `namespace` tools), and Anthropic Messages APIs with vision, `--lo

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `38917ff672f5` · [字段定义](../../DATASET.md)*
