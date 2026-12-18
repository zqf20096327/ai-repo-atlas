# robertkarl/UnbiasedStrata

⭐ 314 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/robertkarl/UnbiasedStrata) · 个人维护

**面向单卡 Linux/Windows 的 Strata 极简本地推理服务器**

PolyStrata v0.1.45-poly.1 的派生版本：保留其两个推理引擎不变，移除安装器、构建/启动期下载与请求路径上的 Python，改用 `git clone + make` 流程产出 C++ 前端 `unbiased-strata`，基于 llama.cpp server 代码提供 OpenAI 风格 `/v1/chat/completions` 等端点，可离线运行。目标环境为单张 NVIDIA GPU（Pascal 或更新）、CUDA 12.x、Linux x86-64，另提供 Windows make.ps1 构建与 Apple Silicon Metal 引擎路径；支持 GGUF、pack 目录、MTP/DSpark 投机解码与图片输入。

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

- 一次 `make build` 产出引擎与 C++ 前端，请求到 token 之间无 Python
- 提供 OpenAI 风格端点：/v1/chat/completions（流式）、/v1/models、/tokenize 等
- 支持 --mmproj 图片输入、reasoning_effort、函数调用与 MTP/DSpark 投机解码
- 可无网络运行：模型文件在联网机器下载后拷贝到推理机

## 适用场景

- 在单张 NVIDIA GPU 的离线机器上本地部署聊天推理服务
- 通过 OpenAI 兼容 API 让现有客户端接入本地 Strata 引擎
- 在 1080 Ti/4090/3090/A6000 等卡上按 CUDA 架构编译对应 runner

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
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 240 --> 321
    line [246, 248, 249, 251, 272, 279, 282, 284, 285, 287, 290, 292, 299, 301, 303, 304, 306, 307, 308, 310, 311, 314, 315, 314]
```

2026-11-19 246 → 2026-12-18 314（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e139de6d7f88` · [字段定义](../../DATASET.md)*
