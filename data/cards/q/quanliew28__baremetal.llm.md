# quanliew28/baremetal.llm

⭐ 376 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/quanliew28/baremetal.llm) · 个人维护

**无操作系统直接在手机上运行 GGUF 大模型的 Rust 推理内核**

一个用 Rust 编写的 no_std 自由内核推理引擎，通过 USB 加载进 POCO F3 内存后直接启动并绘制聊天界面，绕过 Linux/Android/libc；也可在电脑命令行、Android 应用（JNI）或 QEMU 模拟器中运行同一推理核心。支持 GGUF 格式模型，提供 ARM NEON 与标量后端，带 OpenAI 风格 API、网页聊天界面、分布式推理与热停机保护。当前为 alpha 阶段（0.1.0-alpha.2），裸机仅支持 POCO F3 一款手机，大 MoE 模型不支持。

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

- Rust no_std 裸机内核经 fastboot 加载进 RAM，8 核推理并绘制聊天界面
- 一个推理核心四种运行形态：裸机、Android JNI 应用、bmllm 命令行、QEMU
- 提供 OpenAI 风格 API、USB 网页聊天、Wi-Fi 模型下载与分布式推理
- 支持 Qwen3.5/SmolLM2/TinyLlama/LFM3-Omni 等多种 GGUF 模型

## 适用场景

- 在无操作系统的手机上验证大模型端侧推理
- 没有目标手机时用 QEMU 或电脑体验同一内核
- 通过 OpenAI 兼容 API 把手机当作本地推理服务
- 研究裸机 ARM64 内核与 NEON 量化计算核实现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: **baremetal.llm** is a Rust inference engine for GGUF models. The freestanding kernel loads into RAM over USB, star
> L80: |**Bare metal**|Xiaomi POCO F3 (`alioth`, Snapdragon 870)|A freestanding `no_std` kernel, booted into RAM over USB.

## 星数曲线

```mermaid
xychart-beta
    title "quanliew28/baremetal.llm 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 410
    line [29, 182, 231, 246, 253, 266, 351, 366, 376, 376]
```

2026-12-23 29 → 2027-01-02 376（+347）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5e105cbae3c5` · [字段定义](../../DATASET.md)*
