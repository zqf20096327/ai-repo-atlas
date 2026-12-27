# quanliew28/baremetal.llm

⭐ 266 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/quanliew28/baremetal.llm) · 个人维护

**把裸机 Rust 内核直接启动进 Qwen3.5 推理的研究项目**

一个操作系统研究项目（alpha 阶段）：用 no_std Rust 内核替代 Linux/Android，通过 fastboot 将 POCO F3 引导进内存直接运行 LLM，内核自身绘制聊天界面、驱动 8 核 CPU 做推理。同一推理核心支持四种运行形态：裸机手机、Android 应用（JNI 调用）、macOS/主机命令行工具 bmllm、QEMU 模拟。读取标准 GGUF 模型，带 NEON/标量双后端，与 llama.cpp 输出对齐验证。限制：裸机仅支持 POCO F3 一款机型，大 MoE 模型不支持，需解锁 bootloader。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- no_std Rust 内核经 USB 引导进 RAM，不写手机存储，长按电源键可回 Android
- 一个推理核心四种运行形态：裸机、Android 应用、主机命令行、QEMU
- ARM NEON/dot-product 后端与标量参考做 bit-identical 验证，GGUF 模型与 llama.cpp 输出对齐
- 带 failsafe、热停机、触摸输入、USB 网页聊天与 OpenAI 兼容 API 等裸机功能

## 适用场景

- 研究无操作系统环境下 LLM 推理的极限性能
- 在一台旧手机上做 bare-metal 系统开发实验
- 在 QEMU 或自己电脑上体验裸机内核推理而不动手机

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L23: So we wrote a kernel in Rust that does one job: **think**. It loads into RAM
> L71: All four share one inference core (`crates/inference-core`) with a portable
> L23: So we wrote a kernel in Rust that does one job: **think**. It loads into RAM

## 星数曲线

```mermaid
xychart-beta
    title "quanliew28/baremetal.llm 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7 --> 275
    line [29, 182, 231, 246, 253]
```

2026-12-23 29 → 2026-12-27 253（+224）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1ffbf3f25a4b` · [字段定义](../../DATASET.md)*
