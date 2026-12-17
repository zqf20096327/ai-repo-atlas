# benmaster82/Pithos

⭐ 72 · C · MIT · 推送 2026-12-12 · [GitHub](https://github.com/benmaster82/Pithos) · [官网](https://benmaster82.github.io/Pithos/) · 个人维护

**无依赖 C 本地推理引擎：跑 LFM2 系模型并带终端对话与 Agent**

用 C11 从零编写的本地推理引擎，无外部库依赖，仅调用操作系统 API。运行 Liquid AI LFM2/LFM2.5/LFM3 系 GGUF 模型，也以实验方式支持 Qwen3.6/Inkling 2 Mini 等。单一可执行文件内含终端聊天、OpenAI 兼容 HTTP 服务器、网页 Agent（Pandora，带搜索/文件/MCP 工具）、终端 Agent（执行 shell 命令修代码）及基于 LFM3-Audio-2B 的语音转写与合成。提供 Windows/Linux/macOS 预编译二进制，也可 build.cmd/build.sh/make 从源码编译，可选 OpenCL/D3D12/Vulkan GPU 加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一可执行文件：终端聊天、OpenAI 兼容服务器、网页 Agent、终端 Agent、语音
- 零依赖 C11 实现，CPU 内核 AVX2/AVX/NEON，可选 OpenCL/Direct3D 12/Vulkan GPU 加速
- 专家流式读取支持在 16 GB 内存上跑 13.5 GB 模型
- LFM3-Audio-2B 支持 18 种语言的转写、翻译与流式语音输出

## 适用场景

- 在没有云服务的本地笔记本上运行 LFM2 系模型对话
- 给家庭网络提供一个 OpenAI 兼容的本地 API 服务器
- 让终端 Agent 在项目文件夹里跑命令、修代码、跑测试
- 本地语音转写、翻译与语音对话

## 场景标签

`推理引擎` `语音识别` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L38: Pithos is an inference engine written from scratch in C11 with **no dependencies**: no external
> L69: - OpenAI-compatible HTTP server with prompt reuse across turns, also after a restart.
> L103: **Prebuilt binaries** for Windows x64, Linux x64 and Linux ARM64 (experimental) are on the

## 星数曲线

```mermaid
xychart-beta
    title "benmaster82/Pithos 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 33 --> 75
    line [36, 40, 43, 44, 46, 48, 51, 52, 53, 54, 59, 60, 62, 66, 69, 70, 71, 72, 72]
```

2026-11-18 36 → 2026-12-17 72（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `3aa862da1699` · [字段定义](../../DATASET.md)*
