# davide-troiani/moeshift

⭐ 204 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/davide-troiani/moeshift) · 个人维护

**Apple Silicon 上 SSD 流式加载 MoE 大模型的推理引擎**

面向 Apple Silicon Mac 的 MoE 模型 SSD 流式推理引擎：按需加载专家权重以降低常驻内存，使内存不足整机模型容量的 Mac 也能运行大模型。首次启动提供设置向导，内置三个量化模型预设并自动下载，启动本地 OpenAI 兼容 API 服务器（单请求串行处理）；基于 llama.cpp-omni/llama.cpp/ggml 构建。要求 8 GB 以上内存的 Apple Silicon 与 Homebrew，通过 brew 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 专家权重按需 SSD 流式加载，降低推理常驻内存
- 启动本地 OpenAI 兼容服务器，可对接 OpenCode 等客户端
- 设置向导内置 3 个 GGUF 量化模型预设并自动下载准备文件
- 支持 JSON 配置调整内存占用与对话长度

## 适用场景

- 在内存较小的 Mac 上运行大于物理内存的 MoE 大模型
- 作为本地推理后端为 OpenCode 等客户端提供 API
- 在 Apple Silicon 上对比不同推理引擎的吞吐与内存占用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: MoEShift is an SSD-streaming inference engine for Apple Silicon. It loads model experts on demand, leaving more memo
> L67: starts a localhost server that handles one inference request at a time.
> L99: MoEShift builds on tc-mb/llama.cpp-omni,

## 星数曲线

```mermaid
xychart-beta
    title "davide-troiani/moeshift 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 121 --> 211
    line [128, 129, 131, 138, 144, 148, 151, 152, 154, 155, 160, 166, 174, 176, 179, 181, 182, 183, 185, 186, 193, 200, 204]
```

2026-11-22 128 → 2026-12-21 204（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a5431b171114` · [字段定义](../../DATASET.md)*
