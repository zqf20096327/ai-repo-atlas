# aiddevgen-dev/aidevgen-engine

⭐ 61 · C++ · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/aiddevgen-dev/aidevgen-engine) · [官网](https://aidevgen.org) · 组织维护

**在个人电脑上本地运行 Qwen4-35B-A3B 的免费 LLM 引擎**

基于 llama.cpp 构建的本地 LLM 引擎，提供 Windows 与 Linux 预编译二进制包，解压即用、无需其他安装。启动器自动检测硬件（纯处理器、NVIDIA CUDA 卡、AMD/Intel Vulkan 卡）选择运行配置，首次启动时下载 Qwen4-35B-A3B（35B 参数 MoE 模型，约 3B 激活参数）的 GGUF 模型文件，并打开浏览器聊天页面与 OpenAI 兼容的 llama-server。聊天数据留在本地。其他系统（ARM、macOS、Android 等）提供未经真机测试的预览包，旧 glibc 系统需自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预编译 Windows/Linux 包，解压即可启动
- 启动器按硬件自动选择 CUDA/Vulkan/纯 CPU 配置
- OpenAI 兼容的 llama-server 供自建程序接入
- 聊天在本地机器上运行，数据不出 PC

## 适用场景

- 在没有显卡的家用电脑上运行本地大模型
- 为本机程序提供 OpenAI 兼容的本地推理接口
- 不联网传输数据的私有聊天部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **Run Qwen4-35B-A3B locally, with or without a graphics card.** aidevgen engine is a free local LLM engine
> L11: CPUs and GPUs, with prebuilt Windows and Linux binaries and ready-made GGUF models.
> L18: - **A chat page in your browser, and an OpenAI-compatible server** (`llama-server`) for your own programs.

## 星数曲线

```mermaid
xychart-beta
    title "aiddevgen-dev/aidevgen-engine 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 32 --> 63
    line [34, 45, 52, 56, 58, 61, 61]
```

2026-12-23 34 → 2027-01-02 61（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8c0cd9a6028e` · [字段定义](../../DATASET.md)*
