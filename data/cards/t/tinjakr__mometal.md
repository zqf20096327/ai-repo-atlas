# tinjakr/mometal

⭐ 34 · Objective-C++ · MIT · 推送 2026-12-02 · [GitHub](https://github.com/tinjakr/mometal) · 个人维护

**Apple Silicon 本地 LLM 推理引擎，ANE+GPU 共享权重**

用 C++20/Objective-C++/Metal 编写的 Apple Silicon（M1–M5）本地 LLM 推理引擎，无运行时依赖，通过 OpenAI 与 Anthropic 兼容的 HTTP 服务器提供 Qwen3.5/3.8 等混合注意力模型。核心机制是 Neural Engine 做 prefill、GPU 做解码，单拷贝模式下二者读取同一份物理权重页；支持推测解码（DFlash 2 drafter）与 8-bit KV 缓存。单拷贝模式需关闭 SIP 并对 NE 缓存加 ACL；服务器为单请求串行。README 附与 mlx-lm、Splash 的基准测量数据及方法说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Neural Engine 与 GPU 通过 MAP_SHARED 读取同一份物理权重页，prefill 几乎不增内存
- 支持 DFlash 2 推测解码与 8-bit KV 缓存
- 提供 OpenAI 与 Anthropic 兼容的 HTTP 服务器
- mometal build-ane 原生构建 .mlmodelc，SIP 开启时回退 CoreML ANE prefill

## 适用场景

- 在 Mac 上本地运行 Qwen3.5/3.8 等模型
- 给本地工具接一个 OpenAI/Anthropic 兼容的推理服务
- 在 Neural Engine 与 GPU 间分配 prefill/解码以降低内存占用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A local LLM inference engine for Apple Silicon (M1–M5), written in C++20, Objective-C++ and Metal with no runtime de
> L89: - **Single-Copy ANE + Metal GPU Weight Sharing (`--ane-share`)**: Runs dense MLP prefill on Apple's Neural Engine (

## 星数曲线

```mermaid
xychart-beta
    title "tinjakr/mometal 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 28 --> 35
    line [29, 30, 34, 34]
```

2026-12-03 29 → 2026-12-06 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `17c260d00dca` · [字段定义](../../DATASET.md)*
