# robertkarl/UnbiasedStrata

⭐ 316 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/robertkarl/UnbiasedStrata) · 个人维护

**给自托管本地模型的精简推理服务器：clone 编译即用**

PolyStrata 的精简 fork：保留两个推理引擎不变，移除安装器、构建/启动期下载和 Python 中间层，用 llama.cpp 的 server 代码构建 C++ 前端 unbiased-strata，通过子进程启动引擎并提供 OpenAI 风格 /v1/chat/completions API。目标环境为单块 NVIDIA GPU（Pascal 及以上）、CUDA 12.x、Linux x86-64，可为完全离线机器；另支持 Windows 与 Apple Silicon Metal 构建。支持图片输入、推理力度控制与流式输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保留 PolyStrata 引擎，前端改用 llama.cpp server 代码的 C++ 实现
- 一条 make build 产出引擎与前端，运行期无 Python 参与
- 支持 OpenAI 风格 chat/completions、流式、函数调用与图片输入（mmproj）
- 提供 Pascal/Ada/RTX 4090/Windows/Apple Silicon 多平台构建命令

## 适用场景

- 在离线 GPU 机器上自托管本地模型并对外提供 OpenAI 风格 API
- 在 Pascal 老卡（GTX 1080 Ti）上运行量化 GGUF 模型
- 需要图片输入与推理内容控制的本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L39: request and a token. One `make build` on a Linux box with an NVIDIA card produces the engines and a C++ front end,
> L40: `unbiased-strata`, that serves an OpenAI-style chat API from llama.cpp's own server code. The target is one NVIDIA 
> L105: modes: docs/MEMORY_LAYOUT.md. The server answers `/v1/chat/completions` (streaming and not), `/v1/models`,

## 星数曲线

```mermaid
xychart-beta
    title "robertkarl/UnbiasedStrata 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 243 --> 322
    line [249, 251, 272, 279, 282, 284, 285, 287, 290, 292, 299, 301, 303, 304, 306, 307, 308, 310, 311, 314, 315, 314, 316, 316]
```

2026-11-22 249 → 2026-12-21 316（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `506ae79205e2` · [字段定义](../../DATASET.md)*
