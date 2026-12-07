# benmaster82/Pithos

⭐ 60 · C · MIT · 推送 2026-12-06 · [GitHub](https://github.com/benmaster82/Pithos) · [官网](https://benmaster82.github.io/Pithos/) · 个人维护

**个人开发者的本地 LLM 推理引擎，一个可执行文件集成聊天/服务/Agent**

用 C11 从零实现、构建时无外部库依赖的 GGUF 模型推理引擎，主要面向 Liquid AI 的 LFM2/LFM2.5/LFM3 架构，实验性支持 Qwen3.6、Qwen4、Inkling 2 Mini 与 d1-2B。单可执行文件内提供终端聊天、OpenAI 兼容 HTTP 服务、网页 Agent（Pandora）、终端 Agent 以及基于 LFM3-Audio-2B 的语音输入输出。CPU 内核使用 AVX2/AVX/NEON，GPU 后端可选 OpenCL、Direct3D 12 或 Vulkan，支持模型大于空闲内存时从磁盘流式读取专家权重，并可运行于 Xbox One 开发者模式。Windows/Linux/macOS 提供预编译二进制或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单可执行文件集成终端聊天、OpenAI 兼容服务器、网页 Agent、终端 Agent 与语音
- C11 无依赖构建，仅调用操作系统 API（Win32/POSIX）
- 三种可选 GPU 后端（OpenCL/D3D12/Vulkan），--gpu 自动选择
- 模型可超出空闲内存运行：异步预读加专家预测，从磁盘流式加载

## 适用场景

- 在普通笔记本上本地运行 LFM2.5 系列 GGUF 模型
- 局域网内提供 OpenAI 兼容 API（含 Xbox One 主机部署）
- 让终端 Agent 在项目文件夹里执行命令、改代码并跑测试
- 通过 /talk 页面进行语音对话或音频转写翻译

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L38: Pithos is an inference engine written from scratch in C11 with **no dependencies**: no external
> L69: - OpenAI-compatible HTTP server with prompt reuse across turns, also after a restart.
> L16:  OpenAI-compatible API: chat and audio

## 星数曲线

```mermaid
xychart-beta
    title "benmaster82/Pithos 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 65
    line [3, 30, 31, 32, 34, 36, 40, 43, 44, 46, 48, 51, 52, 53, 54, 59, 60, 60]
```

2026-11-02 3 → 2026-12-07 60（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `bf01af650666` · [字段定义](../../DATASET.md)*
