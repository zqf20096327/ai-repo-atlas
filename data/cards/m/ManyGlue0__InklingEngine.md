# ManyGlue0/InklingEngine

⭐ 5 · Rust · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ManyGlue0/InklingEngine) · 个人维护

**为 Inkling 2 Mini 单模型打造的 Rust+CUDA 推理引擎**

针对 Thinking Machines Lab 的 Inkling 2 Mini 模型从零实现的推理引擎，由 Rust 宿主与手写 CUDA kernel 组成，直接运行 Unsloth 与 AtomicChat 的 GGUF 权重文件（AD-Q5_K 至 AD-IQ1_M）。提供 OpenAI 兼容 API，支持推理、工具调用与图像输入；通过量化 KV 缓存扩展上下文长度，8 GB 显卡可经 CPU offload 运行部分专家层；另支持投机解码与最多 8 路并行请求。用 llama.cpp logits 对比与三种解码路径位一致性校验正确性。仅面向这一个模型，不适用于其他模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手写 CUDA kernel，RTX 3090 上 UD-Q4_K_XL 解码 122 tok/s
- 24 GB 显存可容纳约 384k 上下文（4-bit KV 约 393k）
- 8 GB 起 GPU + CPU offload 运行，专家层驻留系统内存
- OpenAI 兼容 API，含工具调用、图像输入与结构化输出

## 适用场景

- 在单张消费级 NVIDIA GPU 上本地运行 Inkling 2 Mini
- 显存不足时用 CPU offload 跑更大量化文件
- 通过 OpenAI 兼容接口接入工具调用与视觉请求
- 长上下文场景下用量化 KV 缓存扩展容量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A from-scratch inference engine for **Inkling 2 Mini** (Thinking Machines Lab) on NVIDIA GPUs: a Rust host, hand-wri
> L5: to AD-IQ1_M (6.8 GiB), with every quantization format decoded natively. It serves an OpenAI-compatible API with reas
> L9: It is built for this one model. That focus is why it is fast: the looped 48-pass schedule, the depth attention,

## 星数曲线

```mermaid
xychart-beta
    title "ManyGlue0/InklingEngine 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-08"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-11-29 3 → 2026-12-08 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2219abeb7137` · [字段定义](../../DATASET.md)*
