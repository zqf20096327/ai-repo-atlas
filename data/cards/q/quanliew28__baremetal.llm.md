# quanliew28/baremetal.llm

⭐ 351 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/quanliew28/baremetal.llm) · 个人维护

**在无操作系统的手机上直接运行 GGUF 大模型的 Rust 推理引擎**

一个面向 GGUF 模型的 Rust freestanding 推理引擎与 no_std 内核，可将 POCO F3 通过 fastboot 直接引导进 Qwen3.5 等模型，绘制自带聊天界面；同一推理核心也可作为命令行工具 bmllm 在电脑上运行、以 JNI 方式嵌入 Android 应用或在 QEMU 中模拟运行。支持 8 核推理、ARM NEON 后端、OpenAI 格式 API、USB 网页聊天界面与分布式推理。项目处于 alpha 阶段（0.1.0-alpha.2），裸机路径目前只验证了一款手机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 同一 Rust 推理核心支持裸机内核、Android 应用、命令行与 QEMU 四种运行方式
- 裸机模式下提供触摸/USB 串行输入、屏幕聊天界面、热保护与看门狗等 failsafe 机制
- 支持 OpenAI 格式 API、USB 网页界面与跨设备的分布式推理
- 标量与 ARM NEON/dot-product 量化后端，结果与 llama.cpp 按文档核对

## 适用场景

- 在没有操作系统加载的手机上直接运行本地大模型
- 研究裸机（bare-metal）ARM64 推理内核与系统开发
- 在 Android 应用或电脑命令行中复用同一推理引擎
- 用 QEMU 在无真机的情况下验证内核启动流程

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: **baremetal.llm** is a Rust inference engine for GGUF models. The freestanding kernel loads into RAM over USB, star
> L80: |**Bare metal**|Xiaomi POCO F3 (`alioth`, Snapdragon 870)|A freestanding `no_std` kernel, booted into RAM over USB.
> L85: All four share one inference core (`crates/inference-core`) with a portable

## 星数曲线

```mermaid
xychart-beta
    title "quanliew28/baremetal.llm 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 383
    line [29, 182, 231, 246, 253, 266, 351]
```

2026-12-23 29 → 2026-12-30 351（+322）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7bc645767391` · [字段定义](../../DATASET.md)*
