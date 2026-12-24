# quanliew28/baremetal.llm

⭐ 231 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/quanliew28/baremetal.llm) · 个人维护

**无操作系统的 Rust 内核直接在手机上运行 LLM**

用 Rust 编写的 no_std 裸机内核，通过 fastboot 加载到 POCO F3 内存后直接运行 GGUF 格式语言模型（Qwen3.5 0.8B、SmolLM2、TinyLlama 等），不依赖 Linux 或 Android；断电重启即恢复 Android，不写入手机存储。同一推理核心以四种形式运行：裸机、Android 应用（JNI）、主机命令行工具 bmllm、QEMU 模拟。含 8 核并行推理、热保护停机、与 llama.cpp 逐 token 一致性验证。当前为 alpha 阶段，裸机仅支持 POCO F3 一款机型，仅 CPU 推理，不支持大型 MoE 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- Rust no_std 内核从 fastboot 直接引导进 LLM，不写入手机存储
- 一套推理核心四端运行：裸机、Android 应用、CLI、QEMU
- 标量与 ARM NEON/dot-product 双后端，量化内核与 llama.cpp 输出逐 token 一致
- 热保护、看门狗与 failsafe 机制保障返回 Android

## 适用场景

- 在旧 Android 手机上无需操作系统直接运行小型语言模型
- 在电脑上通过 QEMU 体验裸机 LLM 内核
- 在 ARM64 设备上做推理性能与功耗基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: So we wrote a kernel in Rust that does one job: **think**. It loads into RAM
> L24: over USB, starts all 8 CPU cores, draws its own chat screen and runs the model.
> L71: All four share one inference core (`crates/inference-core`) with a portable

## 星数曲线

```mermaid
xychart-beta
    title "quanliew28/baremetal.llm 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 14 --> 197
    line [29, 182]
```

2026-12-23 29 → 2026-12-24 182（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f9edf78cd75b` · [字段定义](../../DATASET.md)*
