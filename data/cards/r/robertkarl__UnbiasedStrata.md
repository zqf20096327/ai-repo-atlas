# robertkarl/UnbiasedStrata

⭐ 304 · C++ · MIT · 推送 2026-12-03 · [GitHub](https://github.com/robertkarl/UnbiasedStrata) · 个人维护

**Strata 的极简分支：单 NVIDIA GPU 本地推理服务**

PolyStrata v0.1.45 的分支，保留其两个推理引擎不变，移除安装器、构建/启动下载和请求到 token 之间的 Python 层；在 Linux + NVIDIA GPU 机器上一次 make build 产出引擎与基于 llama.cpp server 代码的 C++ 前端 unbiased-strata，提供 OpenAI 风格聊天 API（/v1/chat/completions、/v1/models 等）。支持图片输入（mtmd 编码）、推测解码、Metal（Apple Silicon）与多款 Qwen/DeepSeek/Inkling 模型的打包与离线部署，模型文件需人工下载拷贝，fork 本身不做下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次 make build 产出引擎与 C++ 前端，无安装器、无运行时 Python
- 提供 OpenAI 风格 HTTP API（流式与非流式、函数调用、reasoning_content）
- 支持图片输入与 CUDA/Metal 两种推测解码路径
- 附带测试命令与同卡对上游的逐 workload 实测记录

## 适用场景

- 在离线/内网的单卡 Linux 机器上自托管 OpenAI 兼容聊天 API
- 本地跑量化 GGUF 与 Strata 原生打包模型并对比性能
- 带仪表盘图片的图文问答推理服务

## 场景标签

 · 领域:LLM 基础设施/推理运行时

## 证据(README 行号)

> L36: unchanged and replaces everything around them: no installer, no downloads at build or start, no Python between a
> L37: request and a token. One `make build` on a Linux box with an NVIDIA card produces the engines and a C++ front end,
> L90: modes: docs/MEMORY_LAYOUT.md. The server answers `/v1/chat/completions` (streaming and not), `/v1/models`,

## 星数曲线

```mermaid
xychart-beta
    title "robertkarl/UnbiasedStrata 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 143 --> 318
    line [157, 225, 231, 232, 234, 235, 237, 244, 246, 248, 249, 251, 272, 279, 282, 284, 285, 287, 290, 292, 299, 301, 303, 304]
```

2026-11-07 157 → 2026-12-07 304（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0b33f75176a5` · [字段定义](../../DATASET.md)*
