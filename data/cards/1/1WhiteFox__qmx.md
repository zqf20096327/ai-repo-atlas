# 1WhiteFox/qmx

⭐ 3 · C · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/1WhiteFox/qmx) · 个人维护

**零依赖 C99 本地 LLM 推理运行时与 .qmx 模型格式**

以单一 C99 代码库实现的本地推理引擎，无外部依赖，提供 .qmx v1.1 模型格式、6 种量化档位与 23 个 ISA 后端自动检测。附 4 个应用：OpenAI 兼容 HTTP 服务器（含离线 Web UI）、CLI 运行器、终端 UI 与困惑度评估器。支持 RAM/mmap、Flash XIP 零拷贝与双缓冲流式三种内存模式，可在 STM32 微控制器到 AVX-512/ARM64 桌面上运行。模型经纯 NumPy 打包工具从 SafeTensors/GGUF/llama2.c 转换；可用预编译包免编译试用，也可 Makefile 源码构建。作者声明代码按 AS-IS 提供且大部分实现由 AI 在其指导下编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖纯 C99 实现，23 个 ISA 后端自动检测与运行时自动调优
- .qmx v1.1 格式：6 种量化档位、CRC32 校验、Tile-Major 16x32 布局
- 三种内存模式：RAM/mmap、Flash/ROM XIP（0-malloc/0-stdio/0-libm）、磁盘/SPI Flash/HTTP Range 流式
- OpenAI 兼容 qmx-server 含离线 Web UI 与 Prefix KV-Cache 复用

## 适用场景

- 在 STM32 等微控制器上运行小型量化 LLM 并做 GPIO/ADC 函数调用
- 在老旧硬件（Pentium/Win98/MS-DOS）上做本地推理实验
- 本地启动 OpenAI 兼容服务器并离线网页聊天
- 将 HuggingFace/GGUF 模型转换为 .qmx 格式并评估困惑度

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: Born as the ideological successor to Tunguzka-LLM (a retro Socket 7 inference experiment), qmx has grown into a unif
> L11: Local LLM runtimes usually split into two extremes: massive multi-dependency frameworks built exclusively for moder
> L29:  * **qmx-server** — zero-dependency OpenAI-compatible HTTP server (/v1/chat/completions, SSE streaming, Prefix KV-C

## 星数曲线

```mermaid
xychart-beta
    title "1WhiteFox/qmx 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `97504783e4c5` · [字段定义](../../DATASET.md)*
