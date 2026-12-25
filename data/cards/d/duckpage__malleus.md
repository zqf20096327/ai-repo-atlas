# duckpage/malleus

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/duckpage/malleus) · 组织维护

**面向 AMD Strix APU 的本地 LLM 推理引擎，针对长 prompt**

DuckPage 开源的 LLM 推理引擎，用 Rust 主机与手写 HIP 内核实现，目前仅支持 AMD RDNA 3.5 APU（gfx1150/gfx1151），其他 GPU 在开发中。针对长 prompt 场景做优化：预填充分块、KV/索引预算、MTP 投机解码头与专家缓存。以单个 Rust 二进制与 rootless 容器提供，通过一个端口同时暴露 OpenAI 与 Anthropic 兼容 API，运行时不依赖 Python，serve/run 不发起网络连接。要求 Linux 主机、amdgpu 驱动与 /dev/kfd。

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

- 手写 HIP 内核与 GGUF v3 容器格式的 .malleus 权重文件（MLS4/MLS8 量化）
- 一个端口同时提供 OpenAI Chat Completions 与 Anthropic Messages 兼容 API，支持流式、工具调用与图像输入
- 模型加载/卸载状态目录接口（/models、/props、SSE 状态推送）
- 内置 bench/eval/golden/needle 等基准与验证工具链

## 适用场景

- 在 Strix Point/Strix Halo APU 上本地运行大模型，处理超长上下文 prompt
- 为支持 OpenAI/Anthropic 协议的客户端提供本地推理后端
- 对预填充与解码性能做逐深度基准测量与召回验证

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: **Malleus** is DuckPage's open-source LLM inference engine. Today it targets AMD RDNA 3.5 APUs — **gfx1150**
> L34: |API|OpenAI Chat Completions + Anthropic Messages, streaming, tool calls, `logprobs`, image input, one port|
> L64: - **Host**: a single Rust binary (`malleus`); `unsafe` confined to the HIP bindings; no Python at runtime.

## 星数曲线

```mermaid
xychart-beta
    title "duckpage/malleus 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 8
    line [3, 4, 7, 7]
```

2026-12-05 3 → 2026-12-25 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `31bf9da07b21` · [字段定义](../../DATASET.md)*
