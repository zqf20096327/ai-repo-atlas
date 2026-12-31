# quanliew28/baremetal.llm

⭐ 366 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/quanliew28/baremetal.llm) · 个人维护

**用 Rust 内核在无操作系统手机上直接运行 GGUF 语言模型**

一个 Rust 编写的 GGUF 推理引擎：以 no_std 自由内核形式经 USB 加载进 POCO F3 内存，启动 8 核并绘制自带聊天界面；同一推理核心还可在电脑命令行、Android 应用（JNI）与 QEMU 模拟器中运行。支持 Qwen3.5、SmolLM2、TinyLlama 等模型，提供 OpenAI 兼容 API、基准测试工具 bmllm 与热停机保护。状态为 alpha，裸机路径目前仅支持一款手机，README 声明版本间可能破坏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 无需 Linux/Android/libc，内核直接经 fastboot boot 进内存运行模型
- 四种运行形态（裸机/Android/CLI/QEMU）共享同一推理核心
- 支持触摸、USB 串行与 USB Web 页面三种交互方式
- 提供 CPU 标量与 ARM NEON 双后端，量化结果与 llama.cpp 逐 token 一致

## 适用场景

- 在旧安卓手机上离线跑小型语言模型做实验
- 研究裸机（osdev）下的 LLM 推理与内存管理
- 在没有操作系统的环境里提供 OpenAI 兼容 API
- 在 QEMU 中体验内核而无需真机

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: **baremetal.llm** is a Rust inference engine for GGUF models. The freestanding kernel loads into RAM over USB, star
> L6:  Just a Rust kernel that boots a phone straight into a language model.
> L85: All four share one inference core (`crates/inference-core`) with a portable

## 星数曲线

```mermaid
xychart-beta
    title "quanliew28/baremetal.llm 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 399
    line [29, 182, 231, 246, 253, 266, 351, 366]
```

2026-12-23 29 → 2026-12-31 366（+337）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9f5067eacd9a` · [字段定义](../../DATASET.md)*
