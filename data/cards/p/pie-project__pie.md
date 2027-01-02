# pie-project/pie

⭐ 255 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/pie-project/pie) · [官网](https://pie-project.org) · 组织维护

**可编程推理引擎：以 WebAssembly 程序自定义模型服务行为**

Pie 是一个可编程的高性能模型服务引擎，模型以 Poem 定义运行，inferlet（WebAssembly 程序）可与模型一同运行，直接控制前向传播与 KV/模型状态，用 Python、JavaScript 或 Rust 编写自定义解码、采样、缓存与 agent 循环。后端支持 CUDA、Metal、Vulkan、WebGPU、ROCm 与 XLA。pie-server 内置 OpenAI/Anthropic/Gemini 兼容端点，支持 LoRA 适配器、量化权重与 GGUF 导入，提供 Python/Node 及 C/Swift/Kotlin 绑定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- inferlet 沙箱程序自定义解码、投机解码与 agent 循环
- KV/模型工作集可跨请求持久化与分支（forkable state）
- 内置 OpenAI、Anthropic、Gemini 兼容服务端点
- 支持 PEFT LoRA 批量服务与 GGUF/量化权重导入

## 适用场景

- 为模型服务编写自定义解码与采样逻辑
- 以投机解码或 agent 循环扩展推理流程
- 跨请求持久化并分支 KV 工作集
- 多后端（CUDA/Metal/Vulkan 等）部署推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **Pie** is a programmable inference engine that runs WebAssembly programs
> L11: Poem and run on CUDA, Metal, Vulkan, WebGPU, ROCm, and XLA.
> L43: `pie-server` exposes OpenAI, Anthropic, and Gemini-compatible endpoints out of

## 星数曲线

```mermaid
xychart-beta
    title "pie-project/pie 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 245 --> 256
    line [246, 247, 249, 250, 251, 252, 253, 254, 255, 255]
```

2026-12-03 246 → 2027-01-02 255（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2b3d52b747ef` · [字段定义](../../DATASET.md)*
