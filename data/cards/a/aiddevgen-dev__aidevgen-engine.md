# aiddevgen-dev/aidevgen-engine

⭐ 61 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/aiddevgen-dev/aidevgen-engine) · [官网](https://aidevgen.org) · 组织维护

**在自有 PC 上本地运行 Qwen4-35B-A3B 的免费 LLM 引擎**

基于 llama.cpp 构建的本地 LLM 推理引擎，面向想在自有硬件上运行 Qwen4-35B-A3B（35B 参数 MoE，约 3B 激活参数）的用户。提供 Windows 与 Linux 预编译二进制，解压即可运行；启动器检测硬件后自动在 CPU、NVIDIA（CUDA）或 AMD/Intel（Vulkan）后端间选择，首次启动下载现成 GGUF 模型，并开启浏览器聊天页与 OpenAI 兼容服务器（llama-server）。旧版 Linux 需从源码构建；ARM/macOS/Android 等为未经真机测试的预览包。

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

- 预编译 Windows/Linux 二进制，解压即用，无其他安装步骤
- 启动器按硬件自动选择 CPU、CUDA 或 Vulkan 后端
- 内置浏览器聊天页与 OpenAI 兼容服务器 llama-server
- 提供 Qwen4-35B-A3B 现成 GGUF 模型及多平台预览包

## 适用场景

- 在无独立显卡的 PC 上用 CPU 本地运行 LLM
- 为自有程序接入本地 OpenAI 兼容推理服务
- 私有化部署聊天，对话数据不离开本机

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: **Run Qwen4-35B-A3B locally, with or without a graphics card.** aidevgen engine is a free local LLM engine
> L11: built on llama.cpp: fast, verified local LLM inference on consumer
> L19: - **A chat page in your browser, and an OpenAI-compatible server** (`llama-server`) for your own programs.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a487d3c459b8` · [字段定义](../../DATASET.md)*
