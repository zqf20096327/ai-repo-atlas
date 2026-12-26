# quanliew28/baremetal.llm

⭐ 253 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/quanliew28/baremetal.llm) · 个人维护

**在无操作系统的手机上直接运行 LLM 推理的 Rust 内核**

用 Rust no_std 编写的裸机内核，通过 fastboot 加载进 RAM 后在 Xiaomi POCO F3 上直接运行 GGUF 格式模型，启用全部 8 个 CPU 核并在屏幕上绘制聊天界面；同一推理核心以 Android 应用（JNI）、命令行工具 bmllm 和 QEMU 三种形式复用。内核不写入手机存储，长按电源键可回到 Android。状态为 alpha，裸机路径目前仅支持 POCO F3 一款设备；GPU 仅对 27B 三值模型生效，无 NPU 加速，大混合专家模型不受支持。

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

- 一个推理核心，四种运行方式：裸机、Android 应用、命令行、QEMU
- 裸机路径不写入手机存储，长按电源键可回到 Android
- 读取标准 GGUF 文件，Llama 系模型输出与 llama.cpp 逐 token 一致
- ARM NEON/dot-product 后端与标量参考做位级一致性测试

## 适用场景

- 在解锁 bootloader 的 POCO F3 上体验无操作系统直接推理
- 没有对应手机时在 QEMU 中启动同一内核
- 作为 Android 应用或桌面 CLI 跑模型与基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6:  Just a Rust kernel that boots a phone straight into a language model.
> L23: So we wrote a kernel in Rust that does one job: **think**. It loads into RAM
> L66: |**Bare metal**|Xiaomi POCO F3 (`alioth`, Snapdragon 870)|A freestanding `no_std` kernel, booted into RAM over USB.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e0dfbdaaa2e6` · [字段定义](../../DATASET.md)*
