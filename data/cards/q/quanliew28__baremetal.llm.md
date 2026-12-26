# quanliew28/baremetal.llm

⭐ 246 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/quanliew28/baremetal.llm) · 个人维护

**用 Rust 内核让手机脱离操作系统直接运行 LLM 的研究项目**

一个以 no_std Rust 内核为核心的实验项目：通过 fastboot 将内核加载进 RAM，绕过 Android/Linux 直接在小米 POCO F3 的 8 核 CPU 上运行 GGUF 格式语言模型，并提供触屏、USB 串口和 USB 网页三种聊天界面，长按电源可回到 Android，不写入手机存储。同一推理内核还提供 Android 应用（JNI 调用）、命令行工具 bmllm 和 QEMU 仿真三种运行方式。README 声明为 alpha 阶段的开发者预览，裸机模式仅支持 POCO F3 一款机型；需要解锁 bootloader，GPU 加速仅覆盖 27B 三值模型，无 NPU 加速。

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

- 免操作系统裸机运行：fastboot boot 加载进 RAM，不写入手机存储
- 一套推理内核四种运行方式：裸机、Android 应用、命令行 bmllm、QEMU
- ARM NEON/dot-product 与可移植标量双后端，量化核与 llama.cpp 输出逐 token 一致（测试提示词上）
- 内置热停机与 panic/挂起自恢复等 failsafe 机制

## 适用场景

- 在无操作系统的裸机 ARM64 环境下体验本地 LLM 推理
- 用 QEMU 或桌面命令行研究 bare-metal 推理内核的实现
- 在 Android 应用中加载自己的 GGUF 模型做聊天与基准测试
- 对比同一机型上裸机与 llama.cpp 的推理性能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6:  Just a Rust kernel that boots a phone straight into a language model.
> L66: |**Bare metal**|Xiaomi POCO F3 (`alioth`, Snapdragon 870)|A freestanding `no_std` kernel, booted into RAM over USB.
> L71: All four share one inference core (`crates/inference-core`) with a portable

## 星数曲线

```mermaid
xychart-beta
    title "quanliew28/baremetal.llm 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 267
    line [29, 182, 231, 246]
```

2026-12-23 29 → 2026-12-26 246（+217）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `85775acbfa29` · [字段定义](../../DATASET.md)*
