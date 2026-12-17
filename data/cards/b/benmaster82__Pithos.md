# benmaster82/Pithos

⭐ 74 · C · MIT · 推送 2026-12-12 · [GitHub](https://github.com/benmaster82/Pithos) · [官网](https://benmaster82.github.io/Pithos/) · 个人维护

**面向 Liquid AI LFM2 系列模型的零依赖 C 本地推理引擎**

用 C11 从零实现、构建期无外部库的本地推理引擎，运行 Liquid AI LFM2/LFM2-MoE/LFM3 架构的 GGUF 模型，并实验性支持 Qwen3.6/Qwen4、Inkling 2 Mini 与 d1-2B。单可执行文件提供终端对话、OpenAI 兼容 HTTP 服务器、带工具调用的 Web 代理 Pandora、终端 Agent，以及基于 LFM3-Audio-2B 的语音转写/翻译/合成。CPU 内核支持 AVX2/NEON，GPU 加速可选 OpenCL、Direct3D 12 或 Vulkan；专家可从磁盘流式读取以运行超出内存的模型。Windows/Linux/macOS 提供预编译二进制，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖单可执行文件：终端聊天、OpenAI 兼容服务器、Web 代理与终端 Agent
- 可选 OpenCL/Direct3D 12/Vulkan GPU 加速，默认自动选择最快后端
- 专家流式读取（--stream-experts）支持模型大于内存的场景
- LFM3-Audio-2B 提供 18 语言转写/翻译与流式语音输出

## 适用场景

- 在笔记本上本地运行 LFM2.5 模型并通过 OpenAI 兼容 API 接入
- 家庭网络中用 Xbox 提供本地推理服务器
- 在终端让 Agent 自动修复失败的测试
- 本地语音对话与音频转写/翻译

## 场景标签

`推理引擎` `模型网关` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A dependency-free C inference engine for Liquid AI's LFM2 / LFM2.5 / LFM3 and d1 models, Qwen3.6, Qwen4 and Inkling
> L38: Pithos is an inference engine written from scratch in C11 with **no dependencies**: no external
> L73: - OpenAI-compatible HTTP server with prompt reuse across turns, also after a restart.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2d18f6175853` · [字段定义](../../DATASET.md)*
