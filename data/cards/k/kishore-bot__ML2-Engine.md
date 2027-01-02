# kishore-bot/ML2-Engine

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/kishore-bot/ML2-Engine) · 个人维护

**在 Android ARM64 手机上快速运行 GGUF 语言模型的 Rust 推理引擎**

以 Rust 编写的本地推理引擎，读取 GGUF 格式模型，在 Android ARM64 手机/平板上生成文本，支持 CLI、C/C++、Kotlin 三种接口。核心机制包括：按处理器特性在运行时选择 I8MM/dot product/FP16 自研内核、Adreno GPU 参与 Q8_0 与 Q4_K_M 部分计算、权重原地重排降低内存占用、按设备温度与内存调节线程数、猜测校验加速重复文本、prompt 前缀状态可保存复用。限制：上下文最长 8,192 tokens，Gemma 3 视觉张量与 27B 模型被拒绝，部分架构未在手机上实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 实现的 GGUF 本地推理，提供 CLI、C 接口、Kotlin 三种使用方式
- Adreno GPU 参与 Q8_0/Q4_K_M 计算，按设备短测自动判定是否启用
- 自研 ARM 内核按 I8MM/dot product/FP16 运行时选择
- 对话历史复用与 prompt 前缀状态持久化，减少重复读取

## 适用场景

- 在 Android 应用中离线运行小型 LLM 生成回复
- 在手机或平板上用命令行测试 GGUF 模型
- 基于 Android ARM64 的端侧对话应用开发

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  ML2 Engine. Fast language models on Android ARM64, written in Rust
> L19: ML2 runs GGUF models on an Android phone or tablet. The processor does the work, and on the Snapdragon SM7675 and s
> L130: |Architectures|`qwen3`, `lfm2`, `lfm2moe` (LFM2-8B-A1B), `llama` (Llama 3.2 and SmolLM2), `qwen2` (Qwen 2.5), `gem

## 星数曲线

```mermaid
xychart-beta
    title "kishore-bot/ML2-Engine 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5d9d246ae456` · [字段定义](../../DATASET.md)*
