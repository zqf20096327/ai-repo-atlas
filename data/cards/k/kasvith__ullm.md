# kasvith/ullm

⭐ 5 · TypeScript · 推送 2026-12-05 · [GitHub](https://github.com/kasvith/ullm) · [官网](https://ullm.kasvith.me) · 个人维护

**在浏览器里运行 LLM 推理的 Rust/WASM 运行时**

将 Rust 编写的推理运行时编译为 WebAssembly，通过 WebGPU 直接驱动 GPU 完成模型推理；JS 宿主仅提供文件、GPU 缓冲与内核、正则等系统调用层。模型从 Hugging Face 以 safetensors 一次性加载，权重可在加载时于 GPU 上量化为 8/4 比特并持久化到 OPFS。会话（token、KV cache、采样器状态）可保存为文件并在其他标签页或 worker 中恢复。支持 Llama、Mistral、Qwen2/3、Phi 系列等架构，并附正确性与速度校验脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 运行时编译为 WASM，经 WebGPU 直接驱动 GPU 推理
- 模型从 Hugging Face safetensors 加载，支持 8/4 比特 GPU 量化并缓存于 OPFS
- 会话快照（含 KV cache 与采样器状态）可跨标签页/worker 恢复
- 支持 Llama、Mistral、Qwen2/3、Phi 系列架构

## 适用场景

- 在浏览器中本地运行 LLM 对话，模型权重持久化后无需重复下载
- 将进行中的会话迁移到另一标签页或 worker 继续对话
- 对比运行时输出与 Hugging Face transformers 参考实现做正确性校验

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: LLM inference in the browser: a Rust runtime compiled to WebAssembly that drives WebGPU directly.
> L25: Needs Bun, Rust with the `wasm32-unknown-unknown` target, and Chrome (WebGPU).

## 星数曲线

```mermaid
xychart-beta
    title "kasvith/ullm 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-05 5 → 2026-12-10 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `22e5446ca475` · [字段定义](../../DATASET.md)*
