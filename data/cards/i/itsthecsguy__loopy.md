# itsthecsguy/loopy

⭐ 81 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/itsthecsguy/loopy) · 个人维护

**本地运行 GGUF/EXL3 模型的自托管 LLM 推理引擎**

用 Rust 编写的自托管 LLM 推理引擎，支持在 Apple Silicon（Metal）、iPhone（iOS 原生应用）和带 NVIDIA GPU 的 Linux（CUDA）上本地运行 GGUF 与 EXL3 格式模型。提供终端聊天、Web UI、iOS 应用三种交互方式，暴露兼容 OpenAI 和 Anthropic 客户端的 HTTP API，支持 `loopy serve` 多用户并行批处理与投机解码 drafter。安装方式包括 GitHub Releases 二进制压缩包和 cargo 从源码构建；内置若干模型名可 `loopy pull` 下载，也可直接传入本地 GGUF 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 GGUF 与 EXL3 模型格式，覆盖 Metal/CUDA/iOS 三类运行环境
- 提供兼容 OpenAI 与 Anthropic 客户端的本地 HTTP API（/v1/chat/completions）
- 支持 `loopy serve --parallel` 连续批处理多用户服务
- 支持 DFlash/DSpark/MTP 等投机解码 drafter 与内置模型名下载（loopy pull）

## 适用场景

- 在 Apple Silicon Mac 或 iPhone 上离线本地运行语言模型
- 在 Linux NVIDIA GPU 机器上自托管推理并接入现有 OpenAI/Anthropic 客户端
- 通过终端或 Web UI 与模型对话而无需外部服务器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Run GGUF and EXL3 language models locally on Apple Silicon Macs, iPhone (iOS), or Linux machines with NVIDIA GPUs. C
> L60: Download the archive for Apple Silicon or Linux CUDA from GitHub Releases. Extract it and put `loopy` on your `PATH
> L119: |OpenAI|`http://127.0.0.1:8080/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/loopy 星数(近 15 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 86
    line [24, 38, 40, 41, 42, 68, 70, 71, 74, 76, 77, 79, 80, 81, 81]
```

2026-12-16 24 → 2027-01-02 81（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `65474cc5fcfc` · [字段定义](../../DATASET.md)*
