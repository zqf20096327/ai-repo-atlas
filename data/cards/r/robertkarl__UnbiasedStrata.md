# robertkarl/UnbiasedStrata

⭐ 315 · C++ · MIT · 推送 2026-12-14 · [GitHub](https://github.com/robertkarl/UnbiasedStrata) · 个人维护

**给有 NVIDIA GPU 的 Linux 用户提供无安装器的本地推理服务器**

PolyStrata 的一个精简分支，保留其两个推理引擎，移除安装器、构建或启动时的下载以及请求与 token 之间的 Python 层。通过 `git clone`、子模块初始化和 `make build` 构建，生成引擎和一个由 llama.cpp 服务器代码构建的 C++ 前端 `unbiased-strata`，用于提供 OpenAI 风格的聊天 API。目标环境为带有 NVIDIA GPU（Pascal 或更新架构）、CUDA 12.x、Linux x86-64 且可能无网络的机器。支持多模态图像输入、推测解码和模型文件准备的离线打包工具。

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

- 单一 `make build` 流程在 Linux+NVIDIA 机器上产出引擎与 C++ 前端
- 前端由 llama.cpp server 代码构建，提供 OpenAI 风格 chat API（流式/非流式、tokenize、tool calls）
- 支持 `--mmproj` 图像输入、CUDA/Metal 推测解码 drafter
- 离线打包工具生成可复现的 pack 与 MTP 目录并发布于 Hugging Face

## 适用场景

- 在无网络的推理机上本地部署 OpenAI 风格聊天 API 服务
- 在单张 NVIDIA GPU 上运行 Qwen/DeepSeek/Inkling 系列量化模型
- 需要绕过安装器与运行时 Python 层、直接从源码构建推理栈的场景

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L37: A fork of PolyStrata v0.1.45-poly.1 that keeps its two inference engines
> L40: `unbiased-strata`, that serves an OpenAI-style chat API from llama.cpp's own server code. The target is one NVIDIA 
> L41: Pascal or newer, CUDA 12.x, Linux x86-64, on a machine that may have no network at all. What was changed and why is

## 星数曲线

```mermaid
xychart-beta
    title "robertkarl/UnbiasedStrata 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 237 --> 322
    line [244, 246, 248, 249, 251, 272, 279, 282, 284, 285, 287, 290, 292, 299, 301, 303, 304, 306, 307, 308, 310, 311, 314, 315]
```

2026-11-18 244 → 2026-12-17 315（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ad560426a295` · [字段定义](../../DATASET.md)*
